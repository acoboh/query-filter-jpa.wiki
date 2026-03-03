If you use Swagger-UI with OpenAPI 3 documentation, you can easily expose an automatic generated documentation of the filter. 

The only thing you need to do is add the dependency for Query Filter OpenAPI library

```xml
<!-- For Spring Boot 3 -->
<dependency>
    <groupId>io.github.acoboh</groupId>
    <artifactId>query-filter-jpa-openapi-3</artifactId>
    <version>2.0.0</version>
</dependency>

<!-- For Spring Boot 4 -->
<dependency>
    <groupId>io.github.acoboh</groupId>
    <artifactId>query-filter-jpa-openapi-4</artifactId>
    <version>2.0.0</version>
</dependency>
```

If you run again the project, the OpenAPI documentation will be generated successfully now.

> Example of Single parameter
[[images/swagger-single-posts.png]]

> Example of multi parameter
[[images/swagger-multi-example.png]]


#### Common issues

The generation of the document needs to match the parameter name with the OpenAPI parameter. To accomplish this, the library first looks up the `@RequestParam` annotation and the properties `name` and `value`. 
If one of these is present, it will use it to search for the actual OpenAPI parameter. If the properties are not used, the library will utilize the parameter name via reflection. In case of any errors, the library will print an error log like this:

```log
i.g.a.q.f.j.o.c.OpenApiCustomiserImpl: Error getting parameter filter on path /posts
```