When you have multiples entities, you can also filter by nested properties. That allows the user to join with multiple entities automatically. 

# Example

Base entity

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

	@OneToMany(mappedBy = "postBlog")
	private List<Comment> comments;

}
```

Related entity by `@OneToMany` annotation

```java
@Entity
public class Comment {

	@Id
	private Long tsid;

	private String comment;

	private int likes;

	@ManyToOne
	@JoinColumn(name = "post_blog_id", nullable = false, updatable = false)
	private PostBlog postBlog;

}
```

Now, you can create the filter definition for the base entity class.

```java
@QFDefinitionClass(PostBlog.class) // Select the entity base model
public class PostFilterDef {

	@QFElement("author")
	private String author;

}
```

Now you can add filters for each of the properties in the relationships. To do this, you just need to specify in the annotation where the property is located, starting from the root and traversing to the desired property, separated by dots. Example:

```java
@QFDefinitionClass(PostBlog.class) // Select the entity base model
public class PostFilterDef {

	@QFElement("comments.likes")
	private String commentsLikes;

}
```

Now if the filter has the `commentsLikes` field, the query will join with the comment class and filter like the following example:

```log
commentsLikes=gt:10
```

```sql
SELECT pb FROM PostBlog pb JOIN Comment c on pb.id = c.post_blog_id WHERE c.likes > 10
```

# Sort with relations

If you want to sort by fields from related classes, by default **QueryFilter** fetch the relations to reach the final property allowing sorts. 

```log
sort=+commentsLikes
```
```sql
SELECT pb.id, 
	-- All needed properties of the PostBlog 
	c.commentsLikes 
FROM PostBlog pb 
FETCH JOIN Comment c on pb.id = c.post_blog_id 
ORDER BY c.commentsLikes ASC
```

You can disable the auto-fetch modifying the property `autoFetch` on `@QFElement` and `@QFSortable` annotations and enable the fetch relations with a custom **Entity-Graph**.
