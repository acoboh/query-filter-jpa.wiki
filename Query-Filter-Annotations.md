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
- **distinct** _(Boolean)_: Enable or disable distinct on JPA Query _(Default: `true`)_
- **defaultPredicate** _(String)_: Used to select a default predicate. Empty if no predicated must be used. [To see info about predicates [click here](#predicates)]
- **defaultSort** _(`@QFDefaultSort[]`)_: Used to create a default sorting option. If the string-filter has sort options, it will be ignored. You can override also programmatically with any of the sort methods on the `QueryFilter` class. The order of each `@QFDefaultSort` annotation is important.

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
- **autoFetch**: If the filter is sortable, you can active Fetch Load automatically allowing sort by nested relations of the root entity.
- **subClassMapping**: If the fields is present on a nested `discriminator` class, you can use it to operated them. _[See more documentation [here](https://github.com/acoboh/query-filter-jpa/wiki/FAQ)]_
- **subClassMappingPath**: Select the level on which the `subClassMapping` change to the discriminator class.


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

You can disable auto fetch also with the property `autoFetch = false` to perform only joins with other relations.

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
            @QFParam(PostFilterDef.class) @RequestParam(required = false, defaultValue = "") QueryFilter<PostBlog> filter) {
        filter.addNewField("userId", QFOperationEnum.NOT_EQUAL, "ADMIN");
        return repository.findAll(filter);
    }
}
```

## QFDiscriminator

If you are using `@DiscriminatorColumn` or **JPA**, you can filter by the type. For example, if you have the following entities:

```java
// Base entity class
@Entity
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
@DiscriminatorColumn(discriminatorType = DiscriminatorType.INTEGER, name = "topic_type_id", columnDefinition = "SMALLINT")
public class Topic {
    // CODE
}

// Discriminator class
@Entity
@DiscriminatorValue("1")
public class Post extends Topic {
    // CODE
}

// Discriminator class
@Entity
@DiscriminatorValue("2")
public class Announcement extends Topic {
    // CODE
}
```

Now, on the QueryFilterDefinition class you can specify a filter for *Discriminator* types.

```java
@QFDiscriminator({ 
    @QFDiscriminator.Value(name = "ANNOUNCEMENT", type = Announcement.class),
    @QFDiscriminator.Value(name = "POST", type = Post.class) 
})
private String type;
```

An example of usage will be with the following filters:

```log
type=eq:POST
type=in:ANNOUNCEMENT,POST
type=ne:POST
```

> **_NOTE_** Only the available classes on the `@QFDiscriminator` annotation, can be used. If you have multiple *Discriminators*, you need to declare all of them.


## QFJsonElement

Another feature allowed on the **Query Filter** library, is to filter on **jsonb** columns of **PostgreSQL**. To use that feature, you need to use the `@QFJsonElement` annotation.

```java
@Entity
@TypeDef(name = "jsonb", typeClass = JsonBinaryType.class)
public class ModelJson {

    // Mode data

    @Type(type = "jsonb")
    @Column(columnDefinition = "jsonb")
    private Map<String, String> jsonbData;
}
```

> **_NOTE_**: JsonBinaryType is a feature from [Hypersistence Utils Library][hypersistence-github]

Now, on the filter, you need to specify the annotation.

```java
@QFJsonElement(value = "jsonbData")
private String jsonb;
```

The usage of this field is a little bit different. You need to specify the key and the value of the json like this:

```log
jsonb=eq:{'key':'value'}
```

The filter will return all the entities with the key-value pair on the *jsonbData* column.

> **_NOTE_**: The **Query Filter** library will use the `jsonb_extract_path_text` function of PostgreSQL to obtain jsonb data.

The previous filter will execute the following where:

```sql
WHERE jsonb_extract_path_text(jsonb_data, 'key') = 'value'
```

The only available operations are:
- eq
- ne
- like
- starts
- ends

## QFCollectionElement

Another feature present since 0.2.0 release is the `@QFCollectionElement` annotation. It allows to filter with the size of a one to many relation.

```java
@QFCollectionElement("comments")
private String numComments;
```

An example will be the following filter:

```log
numComments=gte:15
```

```sql
SELECT pb FROM PostBlog pb WHERE (
    SELECT count(c.pbid) 
    FROM Comments c
    where c.pbid = pb.id
) > 15
```

The only available operations are:
- eq
- ne
- gt
- gte
- lt
- lte

# Predicates

By default, all the fields filtered will be use an *AND* to concatenate on the same *WHERE* but you can define multiple predicates to merge OR and AND operations. To use that, you need to define the `@QFPredicate` annotation on the **Query Filter Definition** class.

## QFPredicate

The `@QFPredicate` annotation allows you to create multiple **predicates** by expressions. An example can be the following one:

```java
@QFDefinitionClass(PostBlog.class)
@QFPredicate(name = FilterBlogPredicatesDef.OR_LIKES, expression = "likes OR commentLikes")
public class FilterBlogPredicatesDef {

    public static final String OR_LIKES = "or-likes";

    @QFElement("likes")
    private int likes;

    @QFElement("comments.likes")
    private int commentLikes;

    @QFElement("author")
    private String author;
}
```

Now, you can use the predicate **or-likes** and now, if you filter with the **predicate** active, the fields will be use an **OR** instead of an **AND**.

```log
likes=gt:30&commentLikes=gt:50
```

```sql
WHERE likes > 30 OR commentLikes > 50
```

### Default predicate

You can configure a default **predicate** on the `@QFDefinitionClass` annotation.

```java
@QFDefinitionClass(value = PostBlog.class, defaultPredicate = FilterBlogPredicatesDef.OR_LIKES)
```

### Missing fields on the expression

By default, all the predicates will include the missing fields on a surrounding **AND** operation. 

```log
likes=gt:30&commentLikes=gt:50&author=eq:Adrian
```

```sql
WHERE (likes > 30 OR commentLikes > 50) AND author = 'Adrian'
```

You can configure the `@QFPredicate` annotation to select the surrounding operation and select an OR for the missing fields or you can disable all the extra fields. For example, if you have the following predicate:

```java
@QFPredicate(name = FilterBlogPredicatesDef.OR_LIKES, expression = "likes OR commentLikes", includeMissing = false)
```

And use the following filter:

```log
likes=gt:30&commentLikes=gt:50&author=eq:Adrian
```

The `author` field will be ignored and the SQL will be only:

```sql
WHERE likes > 30 OR commentLikes > 50
```



### Multiple predicate

You can define multiple `@QFPredicate` annotations on the same class. 

```java
@QFDefinitionClass(PostBlog.class)
@QFPredicate(name = FilterBlogPredicatesDef.OR_LIKES, expression = "likes OR commentLikes")
@QFPredicate(name = FilterBlogPredicatesDef.AND_LIKES, expression = "likes AND commentLikes")
@QFPredicate(name = FilterBlogPredicatesDef.OR_ONLY_AUTHORS, expression = "author OR commentAuthor", includeMissing = false)
@QFPredicate(name = FilterBlogPredicatesDef.OR_AUTHORS, expression = "author OR commentAuthor", includeMissing = true)
public class FilterBlogPredicatesDef {

    /**
     * Or likes predicate name
     */
    public static final String OR_LIKES = "or-likes";

    /**
     * And likes predicate name
     */
    public static final String AND_LIKES = "and-likes";

    /**
     * Or only with authors predicate name
     */
    public static final String OR_ONLY_AUTHORS = "or-only-authors";

    /**
     * Or only authors include missing predicate name
     */
    public static final String OR_AUTHORS = "or-authors";

    @QFElement("likes")
    private int likes;

    @QFElement("comments.likes")
    private int commentLikes;

    @QFElement("author")
    private String author;

    @QFElement("comments.author")
    private String commentAuthor;

    @QFElement("postType")
    private String postType;
}
```

Now, you can select the predicate at runtime. 

```java
@Autowired
private PostBlogRepository repository;

public List<PostBlog> findPostBlog(QueryFilter<PostBlog> qf){
    qf.setPredicate(FilterBlogPredicatesDef.OR_LIKES); // Now use the 'likes OR commentLikes' expression
    return repository.findAll(qf);
}
```

Or you can clear the default one:

```java
@Autowired
private PostBlogRepository repository;

public List<PostBlog> findPostBlog(QueryFilter<PostBlog> qf){
    qf.clearPredicate(); // Now use AND for all fields
    return repository.findAll(qf);
}
```
# Extends Definitions

> **New on 0.3.0 version**

You can extends query filter definitions classes to create common classes with base filter.

```java
public class BaseFilterDef {
    @QFElement("id")
    private String id;
}

@QFDefinitionClass(PostBlog.class)
public class PostBlogFilterDef extends BaseFilterDef {
    @QFElement("author")
    private String author;
}

@QFDefinitionClass(Comments.class)
public class CommentsFilterDef extends BaseFilterDef {
    @QFElement("likes")
    private int likes;
}
```

The base filter should only contains common fields on the same path. Now, the filter `PostBlogFilterDef` and `CommentsFilterDef` will have a common query filter element `id`. It is useful when you need to create common filters like permissions based on SpEL expressions, sorts or other common stuffs.


[hypersistence-github]: https://github.com/vladmihalcea/hypersistence-utils