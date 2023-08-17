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