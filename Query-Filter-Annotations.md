To create a new filter based on an entity, you have to create a new class with the annotation `@QFDefinitionClass`.

This annotation requires a value that must be the base entity class for the filter.

```java
@QFDefinitionClass(PostBlog.class) // Select the entity related model
public class PostFilterDef {
    // Fields for the filter must be declared here
}
```

There are other available options on the `@QFDefinitionClass` annotation:

- **sortable** _(Boolean)_: Used to disable all sortable fields _(Default: `true`)_
- **sortProperty** _(String)_: Used to change the key used to sort any property. Useful when you have a filter element called `sort` _(Default: `sort`)_
- **distinct** _(Boolean)_: Enable or disable distinct on JPA Query _(Default: `true`)_
- **defaultPredicate** _(String)_: Used to select a default predicate. Empty if no predicated must be used. [To see info about predicates [click here](#predicates)]

## QFElement

Once the class is created, the element fields must be configured properly. To create a filter element, there should be created a property for each field. 

For example, if you must create a filter element for a field called `author`, you must define a property on the class like this:

```java
@QFElement("author")
private String authorname;
```

The name of the property will be the field name used on the string filter _(Example: `authorname=eq:acobo`)_. The annotation `@QFElement` indicates that the field could be used with the available operations _(like: `eq`,`gte`,`in`...)_. There are other available options to configure the element:

- **name**: Name to use in the input filter. If it is not specified, it will be used the name of the variable associated
- **subquery**: Use it to sub-query filter instance of join attributes. [See more documentation [here](https://github.com/acoboh/query-filter-jpa/wiki/Subqueries)]
- **sortable**: Define if it is possible to order by the column _(Default `true`)_
- **defaultValues**: Used to configure a default value for the element _(Must be used with **defaultOperation** property)_
- **defaultOperation**: Used to configure a default operation _(Must be used with **defaultValues** property)_
- **caseSensitive**: If True, only case-sensitive string will be match on like operations. Otherwise, all strings will match. _(Default `false`)_
- **arrayTyped**: If true, the queries will be created as _Postgresql ARRAY[]_ _[See more documentation [here](https://github.com/acoboh/query-filter-jpa/wiki/Array-Types)]_
- **isSpPELExpression**: Used to determine the default value as a SpEL Expression _[See more documentation [here](https://github.com/acoboh/query-filter-jpa/wiki/SpEL-Expressions)]_
- **blankIgnore**: Can specify if any filter property is null or empty, will be ignored and removed from the filter
- **order**: Order for resolver filter. It its needed if any `QFilterElement` is a SpEL and needs the values from previous fields

## QFElements

You can aggregate multiple `@QFElement` annotations for the same element of the filter. An example could be match multiple columns. 

```java
@QFElements({ 
    @QFElement("name"),
    @QFElement("description"),
})
private String search;
```

Example of the filter usage:

```log
search=like:text
```

```sql
WHERE name like '%text%' AND description like '%text%'
```

If you want to change the operation used for all the elements to `OR`, you can configure the filter with the `operation` property.

```java
@QFElements(value = { 
    @QFElement("name"),
    @QFElement("description"),
}, operation = PredicateOperation.OR)
private String search;
```

```sql
WHERE name like '%text%' OR description like '%text%'
```

## QFDate

If the filter element is a Date, you must specify the format with the `@QFDate` annotation.

```java
@QFElement("createDate")
@QFDate
private LocalDateTime createDateDefault;
```

The default format is `yyyy-MM-dd'T'HH:mm:ss'Z'` for `UTC` zone _(example: `2023-01-01T00:00:00.000Z`)_. 

You can configure new formats easily:

```java
@QFDate(timeFormat = "yyyy-MM-dd HH:mm:ss")
```

If the entity element is a `Timestamp` and you want to configure only like a Date, you can configure default values for the missing parts. Example:

```java
@QFDate(timeFormat = "yyyy/MM/dd", parseDefaulting = {
    @QFDateDefault(chronoField = ChronoField.HOUR_OF_DAY, value = 12),
    @QFDateDefault(chronoField = ChronoField.MINUTE_OF_HOUR, value = 30),
    @QFDateDefault(chronoField = ChronoField.SECOND_OF_MINUTE, value = 0) })
@QFElement("createDate")
private LocalDateTime createDay;
```

This configuration will add hour, minutes and seconds to the date.

```log
createDay=gte:2023/01/01
```

```sql
WHERE createDate >= '2023-01-01T12:30:00Z'
```

To change the Zone ID you can use the `zoneOffset` property.

## QFSortable

The annotation `@QFSortable` can be used to create a element only to be filterable, you can create a filter with the annotation.

```java
@QFSortable("lastTimestamp")
private Timestamp lastTimestampSortable;
```

The element filter now can only be used to sort by that column but can not be filtered with operations

```log
sort=+lastTimestampSortable
```

## QFBlockParsing

Specifies that this field is blocked during the stage of parsing from the *String* filter to the *QueryFilter* object. If the field is present in the *String*, an exception will be thrown. This is useful when you need to ensure that some fields cannot be filtered by a user but need to be filtered manually in the code. _(For example, usernames, roles, and other sensitive data.)_

```java
@QFElement("userId")
@QFBlockParsing
private String userId;
```

The following filter will thrown an exception:

```log
userId=eq:ADMIN
```

The field can be used with default values or manually by code:

```java
@QFElement(value = "userId", defaultValues = "ADMIN", defaultOperation = QFOperationEnum.NOT_EQUAL)
@QFBlockParsing
private String userId;
```

```java
@RestController
@RequestMapping("/posts")
public class PostRestController {

	@Autowired
	private UserRepository repository;

	@GetMapping
	public List<PostBlog> getPosts(
			@QFParam(PostFilterDef.class) @RequestParam(required = false) QueryFilter<PostBlog> filter) {
        filter.addNewField("userId", QFOperationEnum.NOT_EQUAL, "ADMIN");
		return repository.findAll(filter);
	}
}
```

## QFDiscriminator

_Coming soon more documentation_

## QFJsonElement

_Coming soon more documentation_

# Predicates

_Coming soon more documentation_

## QFPredicate

_Coming soon more documentation_