# Introduction

The QueryFilterJPA Library adds the possibility of creating custom filters with RHS Colon and LHS Brackets with Spring JPA easily. This library is useful for allowing the user to obtain data according to their requirements in an easy way for the programmer. With just a few small configuration classes, users will have the ability to create filters with infinite possibilities.

# Features

* Create filter specifications based on Entity Models
* Convert RHS Colon or LHS Brackets filter into a JPA Query.
* Manually add fields and block operations on each new filter field.
* Create custom predicates for each query filter.
* Expose filter documentation on endpoints.
* Create extended OpenAPI documentation with QueryFilter specification.
* Support for Spring Native on Spring Boot 3

# Installation

You can install the library by adding the following dependency to your project's `pom.xml` file:

#### Spring Boot 2.7.X

```xml
<dependency>
    <groupId>io.github.acoboh</groupId>
    <artifactId>query-filter-jpa</artifactId>
    <version>0.4.0</version>
</dependency>
``` 

#### Spring Boot 3.1.X

```xml
<dependency>
    <groupId>io.github.acoboh</groupId>
    <artifactId>query-filter-jpa-3</artifactId>
    <version>0.4.0</version>
</dependency>
```

# Configuration

#### Spring Boot 2.7.X

If you are running the Query Filter version for Spring Boot 2.7.X, you need to configure Hibernate to use the extended functions for PostgreSQL Arrays. To do that, you need to add the following property to hibernate:

```properties
hibernate.metadata_builder_contributor="io.github.acoboh.query.filter.jpa.contributor.QfMetadataBuilderContributor"
```

> **_NOTE_**: This is not necessary for Spring Boot 3.1.X version
> **_NOTE_**: To see more information about Array Types, see [documentation](https://github.com/acoboh/query-filter-jpa/wiki/Array-Types)


# Getting Started

First of all, you need an entity model. 

```java
@Entity
public class PostBlog {

	public enum PostType {
		VIDEO, TEXT
	}

	@Id
	private Long tsid;

	private String author;

	private String text;

	private double avgNote;

	private int likes;

	private LocalDateTime createDate;

	private Timestamp lastTimestamp;

	private boolean published;

	@Enumerated(EnumType.STRING)
	private PostType postType;

	@OneToMany(mappedBy = "post")
	private List<Comment> comments;

}
```

Once you import the library, creating new filters becomes remarkably easy. To create your first filter, you only need to specify it within a new class.

```java
@QFDefinitionClass(PostBlog.class) // Select the entity related model
public class PostFilterDef {

	@QFElement("author")
	private String author;

	@QFElement("likes")
	private int likes;

	@QFElement("avgNote")
	private double avgNote;

	@QFDate
	@QFElement("createDate")
	private LocalDateTime createDate;

	@QFSortable("lastTimestamp")
	private Timestamp lastTimestamp;

	@QFElement("postType")
	private String postType;

	@QFElement("published")
	@QFBlockParsing
	private boolean published;

	@QFCollectionElement("comments")
	private int comments;

}
```

With the class annotation @QFDefinitionClass, you specify the entity model on which you want to apply the filters. Additionally, you have other annotations to indicate each of the available fields for filtering:

- `@QFElement`: Specifies the field name on which filtering operations can be performed. The field name indicates the text to be used on the RHS or LHS of the filter. _(The name used on RHS or LHS can be overridden with the annotation properties.)_
- `@QFDate`: Specifies that the selected field is a date. You can select the format of the text to be parsed. _(The default format is **yyyy-MM-dd'T'HH:mm:ss'Z'** and the timezone is **UTC**)_
- `@QFSortable`: Specifies that the field is only sortable and cannot be filtered. This is useful when you only want to enable sorting by a field but do not want it to be filterable. _(If you already used the `QFElement` annotation, the field will be sortable by default, and you do not need to use this annotation)_
- `@QFBlockParsing`: Specifies that this field is blocked during the stage of parsing from the *String* filter to the *QueryFilter* object. If the field is present in the *String*, an exception will be thrown. This is useful when you need to ensure that some fields cannot be filtered by a user but need to be filtered manually in the code. _(For example, usernames, roles, and other sensitive data.)_
- `QFCollectionElement`: Specifies that this field will be use as the size of the collection. In other words, yo can filter by the size of the relation. _(For example, you can filter post with a number of comments)_

Once you have created that class, there are only two more steps.

The first step is to enable the **Query Filter** bean processors. You can do that with the following annotation on the main class:

```java
@EnableQueryFilter(basePackageClasses = PostFilterDef.class)
```

> **_NOTE_**: The `basePackageClasses` and `basePackages` are not required by default

The **Query Filter** object is an implementation of the `Specification` interface from JPA. To utilize it, your repository needs to extend the `JpaSpecificationExecutor` interface. This integration enables the Query Filter to work seamlessly with Spring Data JPA and perform dynamic filtering based on the user's input. By combining the Query Filter's custom filtering capabilities with the power of JPA's `Specification` and `JpaSpecificationExecutor`, you can efficiently retrieve data that meets the specified criteria.

```java
public interface PostBlogRepository extends JpaSpecificationExecutor<PostBlog>, JpaRepository<PostBlog, Long> {

}
```

Now you can use the filter on the controller easily:

```java

@RestController
@RequestMapping("/posts")
public class PostRestController {

	@Autowired
	private PostBlogRepository repository;

	@GetMapping
	public List<PostBlog> getPosts(
			@RequestParam(required = false, defaultValue = "") @QFParam(PostFilterDef.class) QueryFilter<PostBlog> filter) {
		return repository.findAll(filter);
	}
}
```

With the `@QFParam` annotation, you can select the filter to be used. By utilizing the `QueryFilter<PostBlog>` object, you can automatically create the final query filter object. Once you have the `filter` object, you have the flexibility to perform operations directly with it or use it directly on the repository.

The `@QFParam` annotation allows you to define a parameter in your controller method, which will be used to receive the filter provided by the client. The Query Filter library will handle the conversion of the client's filter into the `QueryFilter<PostBlog>` object, which can then be used for querying your data.

Once you have the `QueryFilter<PostBlog>` object, you have multiple options for using it:

- Perform Operations with `filter` object: You can manually operate on the `filter` object to further customize the filtering behavior or perform additional actions.
- Use `filter` object with Repository: You can pass the `filter` object directly to the repository's query method that extends `JpaSpecificationExecutor`. The Query Filter will automatically apply the specified filtering criteria to the query.

Both approaches provide a straightforward and efficient way to work with the Query Filter and retrieve data according to the user's requirements.

> _**NOTE**_: The `@RequestParam` annotation should be parametrized with the `defaultValue = ""` option. If the filter is null, the `QueryFilter` object will be null and the default values will be ignored on the final specification query

If you need to manually create the `QueryFilter` object, You can do so easily. You can `@Autowired` the bean `QFProcessor<F,E>`. `F` will be the query filter definition class and `E` the entity class. With this bean you can call the method `QueryFilter<E> newQueryFilter(String input, QFParamType type)` which will return the `QueryFilter<E>` object ready for use.

# How to write *String Filters*

Once you have your service with the **Query Filter** enabled, you can start using **RHS Colon** and **LHS Brackets** standards to filter data effectively.

Following the OpenAPI documentation, you have several options to filter on each field. 

## Allowed operations

- **eq**: Equals
- **ne**: Not equals
- **gt**: Greater than
- **gte**: Greater or equal than
- **lt**: Less than
- **lte**: Less or equal than
- **like**: Like _(for string operations)_
- **starts**: Starts with _(for string operations)_
- **ends**: Ends with _(for string opertions)_
- **in**: IN (in operator of SQL)
- **nin**: Not IN (not it operator of SQL)
- **null**: Is null (is null or is not null. The value must be `false` or `true`)
- **ovlp**: Overlap _(for PostgreSQL arrays)_
- **containedBy**: Contained by _(for PostgreSQL arrays)_

