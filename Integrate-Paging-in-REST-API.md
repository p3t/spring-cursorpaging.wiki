*Some practical real life tips*

---

## Why Cursor-Based Paging?

If you've ever tried offset-based paging on a large dataset, you know the pain: skip 10,000 rows, read 50. The database cries. Your DBA cries. The customers are crying. Everyone cries.

**Cursor-based paging** solves this by remembering *where you left off* rather than counting rows from the start. Think of it like a bookmark in a book, instead of saying "go to page 247" every time, you just flip to where the bookmark is.

This project uses the [`cursorpaging-jpa`](https://github.com/vigier/cursorpaging) library to do exactly that.

---

## The Big Picture

Here's how a paginated request flows through the system:

<center>
<img width="412" height="408" alt="2026-cursorpaging-api" src="https://github.com/user-attachments/assets/2d8e12bb-b18d-47bb-bcb5-40dd72d8a6dd" />
</center>

The cursor in the `next` link is a Base64-encoded blob that contains **all filter and sort state**. On subsequent requests, the client just sends back the cursor -- no need to repeat filters.

---

## Level 1: The Simple Case

Let's start with a straightforward entity that has a few filterable fields to show how REST request parameters can be mapped on entity properties and finally result into an SQL query.

### Defining Filterable Properties

Each entity gets a **Property enum**. The job of the enum is to provide "functions" which can create queries (filters in the wording of the cursorpaging lib) given the concrete parameters.
`FilterableProperty` defines common behaviour of all `**Property` enums and utilities like `convertTo...` functions.

```java
@RequiredArgsConstructor
public enum ItemProperty implements FilterableProperty {

    STATUS(v ->
        attribute(Item_.state).in(convertByName(ItemState.class, v))),

    LAST_MODIFIED_GT(v ->
        attribute(Item_.audit, Audit_.lastModifiedAt).greaterThan(convertToInstant(v))),

    CATEGORY(v ->
        attribute(Item_.category, Category_.id, Id_.value).in(convertToString(v)));

    private final Function<List<?>, QueryElement> toFilter;

    @Override
    public QueryElement createFilter(List<? extends Comparable<?>> values) {
        return toFilter.apply(values);
    }
}
```

Each enum constant is essentially saying: *"When someone sends `?states[]=ACTIVE`, here's the JPA path to filter on."*

The `FilterableProperty` interface provides handy converter methods:

| Method | What it does | Example input |
|---|---|---|
| `convertByName(Enum.class, v)` | Converts strings to enum values (case-insensitive) | `"active"` -> `ItemState.ACTIVE` |
| `convertToInstant(v)` | Converts `OffsetDateTime` or `Instant` | `"2025-01-01T00:00:00Z"` |
| `convertToString(v)` | Converts anything to `String` | Object("Some") -> String("Some") |
| `convertWildcards(v)` | Replaces `*` with `%` for SQL `LIKE` | `"foo*"` -> `"foo%"` |

`FilterableProperty` gracefully handles nulls -- if the value is null or empty, no filter is added. This means you don't need any `if (param != null)` checks in your controller!

### Using Filters in the Controller

```java
public ResponseEntity<ItemPageDto> getItems(
        final List<String> categories,
        final List<ItemStateDto> states,
        final String search,
        final Integer size,
        final String sort,
        final String cursorStr) {

    // Step 1: Validate -- any custom validation logic for parameters here..
    validateSearch(search);

    // Step 2: Deserialize cursor OR build new request
    final var serializer = requestSerializerFactory.forEntity(Item.class);
    final PageRequest<Item> request = serializer
        .stringToPageRequest(cursorStr)       // try cursor first
        .orElse(PageRequest.create(r -> r     // or build fresh
            .filter(ItemProperty.STATUS.with(states))
            .filter(ItemProperty.CATEGORY.with(categories))
            .filter(ItemProperty.SEARCH.with(search))
            .positions(ItemSortProperty.parseSortParam(sort))
            .pageSize(validSize(size))
            .enableTotalCount(true)))
        .withPageSize(size != null ? validSize(size) : null);

    // Step 3: Execute query
    final Page<Item> page = itemService.getPage(request);

    // Step 4: Build response with pagination links
    return ResponseEntity.ok(toPageResponse(page, size, sort, cursorStr));
}
```

> **Note:** When a cursor is provided, the entire filter+sort state is already encoded inside it (the whole cursor concept is based on sorting the data). The controller doesn't re-apply filters -- it just deserializes. Here, parameters are just ignored when provided, you may choose to make parameters/cursor mutally exclusive, or reset the cursor when parameters are provided.

### Page Size Validation

Page sizes are capped to prevent "just give me everything" attacks:

```java
static int validSize(final Integer size) {
    return size != null && size > 0
        ? Math.min(size, MAX_PAGE_SIZE)   // MAX = 500
        : DEFAULT_PAGE_SIZE;              // DEFAULT = 100
}
```

Request `size=999999`? You get 500. Request nothing? You get 100. *Nice try though.*

---

## Level 2: Sorting

### Sort Parameter Format

Sorting uses a `field:direction` format, comma-separated:

```
?sort=name:ASC,createdAt:DESC
```

Each entity defines its own set of **sortable fields** as an enum:

```java
@RequiredArgsConstructor
@Getter
enum ItemSortProperty implements SortableProperty {
    ID(Attribute.of(DbEntity_.id)),
    NAME(Attribute.of(Item_.name)),
    VERSION(Attribute.of(Item_.version)),
    CREATEDAT(Attribute.of(DbEntity_.audit, Audit_.createdAt)),
    LASTMODIFIEDAT(Attribute.of(DbEntity_.audit, Audit_.lastModifiedAt));

    private final Attribute attribute;

    List<Position> parseSortParam(String sort) {
        final var position = new LinkedList<Position>();
        // some nasty string tokenization and name of enum mappings here
        // ...
        return withDefaults(postions); // add Id and last-modified positions when missing
    } 
 
    private static Position positionOf(final SortableFields property, final Order sortDirection) {
        return Position.create(p -> p.attribute(property.getAttribute()).order(sortDirection));
    }

    private static Position idPosition() {
        return positionOf(ID, Order.ASC);
    }

    // ... withDefaults... lastModifiedPosition...
}
```

### Automatic Sort Stabilization (The Safety Net)

Here's a subtle but important detail: cursor paging **requires deterministic ordering**. If two rows have the same `name`, the cursor can't reliably "bookmark" between them.

The system automatically appends two tiebreaker fields if you didn't include them:

```
User requests:        name:ASC
Actually executed:    name:ASC, lastModifiedAt:DESC, id:ASC
```

This ensures every query has a **stable, deterministic sort order**, even if the user only sorts by a non-unique field. Without this, cursors could skip or duplicate rows. No one wants that at 3 AM.

---

## Level 3: Search with Wildcards

The `SEARCH` filter is a cross-field `OR` search that supports wildcard patterns:

```java
SEARCH(v -> {
    var values = convertWildcards(v);   // "*foo*" -> "%foo%"
    return Filters.or(
        ignoreCase(Item_.name).like(values),
        ignoreCase(Item_.description).like(values),
        ignoreCase(Item_.version).like(values),
        ignoreCase(Item_.id, Id_.value).like(values));
});
```

A single `?search=*coffee*` will match across name, description, version, and ID -- all case-insensitive. Wildcards (`*`) are translated to SQL `%` behind the scenes.

---

## Level 4: The "no_tag" Filter (Here Be Dragons)

Now things get interesting. Imagine you have Items that can be tagged. Users want to filter by tags:

```
GET /items?tags[]=tag-1&tags[]=tag-2
```

Simple enough -- find items that have tag-1 OR tag-2. But then someone asks:

> *"Can I also find items that have **no tags at all**?"*

Sure! Just pass the magic value `no_tag`:

```
GET /items?tags[]=no_tag
```

And the real fun: *combine them*:

```
GET /items?tags[]=tag-1&tags[]=no_tag
```

This means: *"Give me items tagged with tag-1 **OR** items with no tags."*

### Why Simple Filters Can't Handle This

A regular `IN` filter works on a column value: `WHERE tag_id IN ('tag-1', 'tag-2')`. But "has no tags" isn't a column value -- it's the **absence of a relationship**. You need a subquery.

### The FilterRule Approach

For cases that go beyond simple attribute matching, the library provides `FilterRule` -- a custom predicate builder:

```java
public static class TagFilterRule implements FilterRule {

    private final List<String> tagIds;
    private final boolean withUntagged;

    @Override
    public Predicate toPredicate(final QueryBuilder cqb) {
        Predicate tagFilter    = tagPredicate(cqb);      // items WITH specific tags
        Predicate noTagFilter  = noTagPredicate(cqb);    // items WITHOUT any tags

        if (tagFilter != null && noTagFilter != null) {
            return cqb.cb().or(noTagFilter, tagFilter);  // combine with OR
        }
        return tagFilter != null ? tagFilter : noTagFilter;
    }
    // ...
}
```

The **tag predicate** uses a subquery with an `EXISTS`:

```sql
-- "Items that have tag-1 or tag-2"
WHERE EXISTS (
    SELECT 1 FROM item i2
    JOIN item_tag it ON it.item_id = i2.id
    WHERE i2.id = item.id
      AND it.tag_id IN ('tag-1', 'tag-2')
)
```

The **no-tag predicate** checks for the *absence* of tags:

```sql
-- "Items that have no tags"
WHERE NOT EXISTS (
    SELECT 1 FROM item i2
    JOIN item_tag it ON it.item_id = i2.id
    JOIN tag t ON t.id = it.tag_id
    WHERE i2.id = item.id
)
```
Using the criteria-builder from the `FilterRule` the no-tag part looks like this (not too pretty but works, even additional criteries would be possible like "no red tag"):
```java
    private Predicate noTagPredicate(final QueryBuilder cqb) {
        final var cb = cqb.cb();

        final var subquery = cqb.<Item>query().subquery(Long.class);
        final var subRoot = subquery.from(Item_.class_);
        final var tags = subRoot.join(Item_.tags);

        subquery.select(cb.literal(1L));
        subquery.where(cb.equal(subRoot, cqb.root())); // additional criteries here if needed

        return cb.not(cb.exists(subquery));
````

> **Why subqueries instead of JOINs?** Because when you combine "has tag X" with "has no tags" in an `OR`, a regular `JOIN` approach creates conflicting join conditions. Subqueries keep each condition independent and composable.

### The Symmetry: "no_item"

Tags themselves have the inverse problem. You can filter tags by which items they're assigned to:

```
GET /tags?items[]=item-1&items[]=no_item
```

This means: *"Give me tags assigned to item-1 **OR** tags not assigned to any item."*

Same `FilterRule` pattern, same subquery approach, mirrored entity. Consistency is nice.

---

## Level 5: Cursor Serialization (The Magic String)

When the API returns a `next` link, it contains a cursor like:

```json
{
  "_links": {
    "next": {
      "href": "/api/items?cursor=eyJmaWx0ZXJzIjp7InN0YXR1cyI6..."
    }
  }
}
```

That Base64 & encrypted blob contains:
- All applied **filters** (including filter rules with their parameters)
- The **sort order**
- The **position** of the last returned element (the "bookmark")

The `RequestSerializer` handles encoding/decoding. Custom `FilterRule` implementations must provide a `parameters()` method to serialize their state and a `name()` for deserialization lookup:

```java
@Override
public Map<String, List<String>> parameters() {
    return Map.of(
        "noTag",  List.of(String.valueOf(withUntagged)),
        "tagIds", tagIds != null ? tagIds : List.of());
}

@Override
public String name() {
    return "TAG_FILTER";  // used to find the right deserializer
}
```

---

## Summary: The Layer Cake
```mermaid
flowchart TD
   REST["`REST Query Parameters
   ?tags[]=x&search=*foo*&size=20&sort=name:ASC`"]
   PROP["Property Enum (FilterableProperty)<br>Maps param values -> Attribute filters<br>Simple: .with(values)<br>Complex: FilterRule with custom predicates"]
REST -> PROP
```

```
  +---------------------------------------------------+
  |              REST Query Parameters                |
  |  ?tags[]=x&search=*foo*&size=20&sort=name:ASC     |
  +---------------------------------------------------+
                        |
                        v
  +---------------------------------------------------+
  |            Property Enum (FilterableProperty)     |
  |  Maps param values -> Attribute filters           |
  |  Simple: .with(values)                            |
  |  Complex: FilterRule with custom predicates       |
  +---------------------------------------------------+
                        |
                        v
  +---------------------------------------------------+
  |            Sorting Enums (SortableProperty)       |
  |  Maps field names -> JPA Attributes               |
  |  Auto-appends lastModifiedAt + id for stability   |
  +---------------------------------------------------+
                        |
                        v
  +---------------------------------------------------+
  |              PageRequest<Entity>                  |
  |  Immutable request object with filters + sort     |
  |  Serializable to/from Base64 cursor               |
  +---------------------------------------------------+
                        |
                        v
  +---------------------------------------------------+
  |        CursorPageRepository.loadPage()            |
  |  Executes query, returns Page<Entity>             |
  +---------------------------------------------------+
                        |
                        v
  +---------------------------------------------------+
  |              Response with _links                 |
  |  self: current page cursor                        |
  |  next: next page cursor (not-present if last page)|
  +---------------------------------------------------+
```

---

## Where to go next?
There are more funny things to do with cursors and paging:
- Batch-jobs can use pages/cursors to traverse large amount of data
- Resource based access & permission management can use filters for fine grained access definitions
- And many more...

Happy paging! May your cursors never expire and your sort orders always be deterministic.
