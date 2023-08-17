If you use Swagger-UI with OpenAPI 3 documentation, you can easily expose an automatic generated documentation of the filter. 

![Image from OpenAPI example](/images/swagger-example-posts.png)

You can easily enable with the following custom annotation on the main class:

```java
@EnableQueryFilterOpenApi(basePackageClasses = PostRestController.class)
```

> **_NOTE_**: The `basePackageClasses` and `basePackages` are not required by default