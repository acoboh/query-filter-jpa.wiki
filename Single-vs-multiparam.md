Since version 2.0.0, there are two ways of creating a controller with a `QueryFilter<>` argument. The old way is with the annotation `@QFParam` and the new way is `@QFMultiParam`.

## @QFParam

```java
@RestController
@RequestMapping("/posts")
public class PostRestController {

	@Autowired
	private PostBlogRepository repository;

	@GetMapping
	public List<PostBlog> getPosts(
			@RequestParam(required = false, defaultValue = "")
			@QFParam(PostFilterDef.class) QueryFilter<PostBlog> filter) {
		return repository.findAll(filter);
	}
}
```

By this way, the user should call the endpoint with a parameter called `filter` and must concatenate all the operations to be applied on the same parameter. For example the user wants to filter by author and a minimum of likes, the operation can be performed this way:

```
GET /posts?filter=author=eq:acobo&likes=gte:3
```

The argument should be URL-encoded, so the final result should be like this:
```GET
GET /posts?filter=author%3Deq%3Aacobo%26likes%3Dgte%3A3
```

Since version 2.0.0, the developer can active a new flag to enable a base64 encode of the filter request param.

```java
@RestController
@RequestMapping("/posts")
public class PostRestController {

	@Autowired
	private PostBlogRepository repository;

	@GetMapping
	public List<PostBlog> getPosts(
			@RequestParam(required = false, defaultValue = "") 
			@QFParam(value = PostFilterDef.class, base64Encoded = true)
			QueryFilter<PostBlog> filter) {
		return repository.findAll(filter);
	}
}
```

Now, the filter should be encoded on base64. Following the previous example, the request should be done like this:


```
GET /posts?filter=YXV0aG9yPWVxOmFjb2JvJmxpa2VzPWd0ZToz
```

The library will decode the base64 parameter and the filter will be created.

### Examples of queries

**RHS Colon Syntax (`field=operation:value`)**

```url
/posts?filter=author=eq:john&likes=gte:10&sort=-createDate
```

_Equivalent SQL:_

```sql
SELECT *
FROM posts
WHERE author = 'john'
  AND likes >= 10
ORDER BY create_date DESC;
```

**LHS Brackets Syntax (`field[operation]=value`)**

```url
/posts?filter=author[eq]=john&likes[gte]=10&sort=-createDate
```

_Same SQL output as above._

## @QFMultiParam

If you want to avoid concat the filter on a single parameter, since 2.0.0 version you can use a new annotation for the controller.

```java
@RestController
@RequestMapping("/posts")
public class PostRestController {

	@Autowired
	private PostBlogRepository repository;

	@GetMapping
	public List<PostBlog> getPosts(
			@QFMultiParam(PostFilterDef.class) QueryFilter<PostBlog> filter) {
		return repository.findAll(filter);
	}
}
```

Now, the library will expose all the fields on different arguments of the endpoint.

```
GET posts?author=acobo&likes=gte:3
```

> Note: On the `@QFMultiparam`, you can just use `=` for the `eq` operation like on the example. `author=eq:acobo` is the same as `author=acobo`

By default, if other parameters are present on the request, they are going to be ignored. This is useful when you need other parameters on the same request. For example:


```java
@RestController
@RequestMapping("/posts")
public class PostRestController {

	@Autowired
	private PostBlogRepository repository;

	@GetMapping
	public List<PostBlog> getPosts(
			@QFMultiParam(PostFilterDef.class) QueryFilter<PostBlog> filter,
			@RequestParam int page, @RequestParam int size) {
		return repository.findAll(filter);
	}
}
```

You can disable and force the user to only use the parameters of the filter using the option `ignoreUnknown = false` on the annotation.

### Examples of queries

**RHS Colon Syntax (`field=operation:value`)**

```url
/posts?author=eq:john&likes=gte:10&sort=-createDate
```

_Equivalent SQL:_

```sql
SELECT *
FROM posts
WHERE author = 'john'
  AND likes >= 10
ORDER BY create_date DESC;
```

**LHS Brackets Syntax (`field=[operation]value`)**

```url
/posts/multi?author=john&likes=[gte]10&sort=-createDate
```
_Same SQL output as above._

> _**NOTE**_: There is a difference in the **LHS syntax** for `@QFMultiParam`: the operator is enclosed in brackets **after** the field name, and the value follows immediately after the closing bracket.
> Example: on QFParam: `author[eq]=john` vs on QFMultiParam: `author=[eq]john`
> 
> _This is necessary to avoid ambiguity when multiple parameters are used without a common `filter` wrapper._


## OpenAPI

For a better experience, both ways are correctly documented on OpenAPI with all the operations allowed on each field. 

See the [OpenAPI Documentation](https://github.com/acoboh/query-filter-jpa/wiki/OpenAPI-Documentation) if you need more details.