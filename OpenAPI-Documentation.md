If you use Swagger-UI with OpenAPI 3 documentation, you can easily expose an automatic generated documentation of the filter. 



You can easily enable with the following custom annotation on the main class:

```java
@EnableQueryFilterOpenApi(basePackageClasses = PostRestController.class)
```

> **_NOTE_**: The `basePackageClasses` and `basePackages` are not required by default

If you run again the project, the OpenAPI documentation will be generated successfully now.

[[images/swagger-example-posts.png]]