If you use Swagger-UI with OpenAPI 3 documentation, you can easily expose an automatic generated documentation of the filter. 

The only thing you need to do is add the dependency for Query Filter OpenAPI library

#### Spring Boot 2.7.X

```xml
<dependency>
    <groupId>io.github.acoboh</groupId>
    <artifactId>query-filter-jpa-openapi</artifactId>
    <version>0.2.1</version>
</dependency>
``` 

#### Spring Boot 3.1.X

```xml
<dependency>
    <groupId>io.github.acoboh</groupId>
    <artifactId>query-filter-jpa-openapi-3</artifactId>
    <version>0.2.1</version>
</dependency>
```

If you run again the project, the OpenAPI documentation will be generated successfully now.

[[images/swagger-example-posts.png]]

#### Common issues

The generation of the document needs to match the parameter name with the OpenAPI parameter. To accomplish this, the library first looks up the `@RequestParam` annotation and the properties `name` and `value`. 
If one of these is present, it will use it to search for the actual OpenAPI parameter. If the properties are not used, the library will utilize the parameter name via reflection. In case of any errors, the library will print an error log like this:

```log
i.g.a.q.f.j.o.c.OpenApiCustomiserImpl: Error getting parameter filter on path /posts
```