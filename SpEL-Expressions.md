You can use SpEL expressions on the default values on any query filter. To use that, you must configure the field annotation.

An example of definition will be:

```java
@QFDefinitionClass(PostBlog.class)
public class FilterBlogSpELDef {

	@QFElement("likes")
	private int likes;

	@QFElement(value = "comments.likes", 
            isSpPELExpression = true, 
            defaultValues = "#likes * 10", 
            defaultOperation = QFOperationEnum.GREATER_THAN, 
            order = 0)
	@QFBlockParsing
	private int commentLikes;

}
```

The commentLikes will be automatically created with the SpEL Expression `#likes * 10`.

Example:

```log
likes=gt:10
```

```sql
SELECT pb FROM PostBlog pb JOIN Comment c on pb.id = c.post_blog_id WHERE pb.likes > 10 AND c.likes > 100
```

## Spring Beans and Security

Query Filter library allows SpEL Security or Bean expressions. If you have beans, you can acquire the data like this:

```java
@Component("webAppUtils")
public class WebAppUtils {

    public String getUsername(){
        return SecurityContextHolder.getContext().getAuthentication().getPrincipal().getUsername();
    }

}
```

```java
@QFDefinitionClass(PostBlog.class)
public class FilterBlogSpELDef {

	@QFElement(value = "author", 
            isSpPELExpression = true, 
            defaultValues = "@webAppUtils.getUsername()", 
            defaultOperation = QFOperationEnum.GREATER_THAN, 
            order = 0)
	@QFBlockParsing
	private String author;

}
```

> **_NOTE_**: To use SpEL Security and Bean expressions, you need the **Spring Security** Library configured. 

## Path variables and parameters 

The Query Filter JPA library allows to use path variables and parameters of each http request. To use that, the library create a map on each SpEL expression adding all the variables. The `_pathVariables` and the `_parameters` maps. Each map has the values of the path variables and parameters.

> **_NOTE_**: The map of `_pathVariables` type is `Map<String,String>` and the map of `_parameters` is `Map<String,String[]>`

For example, if we have the following controller:

```java
@RestController
@RequestMapping("/posts/{pid}/comments")
public class CommentsRestController {

	@GetMapping
	public List<CommentsBlog> getPosts(@PathVariable("pid") String postId,
			@RequestParam(required = false, defaultValue = "") @QFParam(CommentsFilterDef.class) QueryFilter<CommentsBlog> filter) {
		// CODE
	}
}
```

We can define auto-filtering the comments of each post easily:

```java
@QFDefinitionClass(CommentsBlog.class)
public class CommentsFilterDef {

    @QFElement(value = "post.id", // ID of the post
            isSpPELExpression = true, // Configure the SpEL expression
            defaultValues = "#_pathVariables['pid']") // Select the variable 'pid' from the pathVariables map
	@QFBlockParsing
	private String postId;
}
```

Now, by default, all the filters of `CommentsFilterDef` will filter by the *PostID*.