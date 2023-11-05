If you use Swagger-UI with OpenAPI 3 documentation, you can easily expose an automatic generated documentation of the filter. 

The only thing you need to do is add the dependency for Query Filter OpenAPI library

#### Spring Boot 2.7.X

```xml
<dependency>
    <groupId>io.github.acoboh</groupId>
    <artifactId>query-filter-jpa-openapi</artifactId>
    <version>0.1.0</version>
</dependency>
``` 

#### Spring Boot 3.1.X

```xml
<dependency>
    <groupId>io.github.acoboh</groupId>
    <artifactId>query-filter-jpa-openapi-3</artifactId>
    <version>0.1.0</version>
</dependency>
```

> **_NOTE_**: The `basePackageClasses` and `basePackages` are not required by default

If you run again the project, the OpenAPI documentation will be generated successfully now.

[[images/swagger-example-posts.png]]