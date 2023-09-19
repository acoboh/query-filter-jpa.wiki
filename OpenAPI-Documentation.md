If you use Swagger-UI with OpenAPI 3 documentation, you can easily expose an automatic generated documentation of the filter. 

First of all, you need to include de Query Filter OpenAPI library

#### Spring Boot 2.7.X

```xml
<dependency>
    <groupId>io.github.acoboh</groupId>
    <artifactId>query-filter-jpa-openapi</artifactId>
    <version>0.0.3</version>
</dependency>
``` 

#### Spring Boot 3.1.X

```xml
<dependency>
    <groupId>io.github.acoboh</groupId>
    <artifactId>query-filter-jpa-openapi-3</artifactId>
    <version>0.0.3</version>
</dependency>
```

You can easily enable with the following custom annotation on the main class:

```java
@EnableQueryFilterOpenApi(basePackageClasses = PostRestController.class)
```

> **_NOTE_**: The `basePackageClasses` and `basePackages` are not required by default

If you run again the project, the OpenAPI documentation will be generated successfully now.

[[images/swagger-example-posts.png]]