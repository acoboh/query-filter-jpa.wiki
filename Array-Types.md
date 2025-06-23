If you are using **PostgreSQL**, you probably use the array types to save arrays on a single column.

An example of usage is to save multiple *tags* or *labels* of an entity and you can avoid create another table with another relation on the entity.

```java
@Entity
@TypeDef(name = "string-array", typeClass = StringArrayType.class)
public class PostBlog {

    // Other data

    @Type(type = "string-array")
    @Column(columnDefinition = "varchar[]")
    private String[] tags;
}
```

On **PostgreSQL** you can use useful functions like *overlap* two arrays and filter rows. The **Query Filter** library, allows to use multiple array functions of **PostgreSQL**.

## Use ArrayTyped

To configure the field to allow the usage of **PostgreSQL** functions, you need to enable the `arrayTyped` flag on the `@QFElement` annotation.

```java
@QFDefinitionClass(PostBlog.class)
public class ArrayTypeFilterDef {

    @QFElement(value = "tags", arrayTyped = true)
    private String tags;

}
```

## Allowed operations

On the `arrayTyped` fields, you can use the following operations:

- **eq**: Compare equality between two arrays _(Operator **=**)_
- **ne** Compare inequality between two arrays _(Operator **<>**)_
- **gt**: Greater than _(Operator **>**)_
- **gte**: Greater than or equal _(Operator **>=**)_
- **lt**: Less than _(Operator **<**)_
- **lte**: Less than or equal _(Operator **<=**)_
- **in**: _Does the first array contain the second, that is, does each element appearing in the second array equal some element of the first array?_ _(Operator **@>**)_
- **nin**: Negate the **in** operation
- **ovlp**: _Do the arrays overlap, that is, have any elements in common?_ _(Operator **&&**)_
- **novlp**: Negate the **ovlp** operation
- **containedBy**: _Is the first array contained by the second?_ _(Operator **<@**)_
- **notContainedBy**: Negate the **containedBy** operation

> **_NOTE from PostgreSQL_**: The array ordering operators (<, >=, etc) compare the array contents element-by-element, using the default B-tree comparison function for the element data type, and sort based on the first difference. 

> **_NOTE_**: Use the [**PostgreSQL** documentation](https://www.postgresql.org/docs/current/functions-array.html) to check the array functions