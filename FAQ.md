# How to avoid unnecessary joins

Lets take the following example:

```java
@Entity
public class EntityParent {

    @Id
    private String id;

    @ManyToOne
    @JoinColumn(name = "related_id")
    private EntityRelated related;

}

@Entity
public class EntityRelated {
    @Id
    private String id;
}

@QFDefinitionClass(EntityParent.class)
public class EntityFilterDef {

    @QFElement("related.id")
    private String relatedId;

}
```

If you filter by the `relatedId` field, the query will do the following:

```sql
-- relatedId=eq:123
SELECT e FROM EntityParent e 
    JOIN e.related rel
WHERE rel.id = '123'
```

To avoid that join, you need to modify your entity parent class:

```java
@Entity
public class EntityParent {

    @Id
    private String id;

    @Column(name = "related_id")
    private String relatedId;

    @ManyToOne
    @JoinColumn(name = "related_id", insertable = false, updatable = false)
    private EntityRelated related;

    // Always set the relatedId column value
    public void setRelated(EntityRelated related){
        this.related = related;
        this.relatedId = related != null ? related.getId() : null;
    }

}

@QFDefinitionClass(EntityParent.class)
public class EntityFilterDef {

    @QFElement("relatedId")
    private String relatedId;

}
```

Now the same filter will result on the next query:

```sql
-- related=eq:123
SELECT e FROM EntityParent e WHERE e.relatedId = '123'
```


# How to use the `subClassMapping` property

Let's start with the following entity model.

```java
@Entity
@Inheritance(strategy = InheritanceType.JOINED)
public abstract class ParentEntity {
    @Id
    private String id;
}

@Entity
public class SubclassAEntity extends ParentEntity {
    private String subClassField;
}

@Entity
public class SubclassBEntity extends ParentEntity {
    private String text;
}
```

If you need to query by the `ParentEntity` entity, before the **0.3.0** release it was not possible. After the release you can used the `subClassMapping` property. 

```java
@QFDefinitionClass(ParentEntity.class)
public class FilterParentEntityDef {
    @QFElement(value = "subClassField", subClassMapping = SubclassAEntity.class)
    private String subClassAField;
}
```

Also, the `subClassMapping` property can be on related entities.

```java
@Entity
public class RelatedParent {
    @Id
    private String id;

    @ManyToOne
    @JoinColumn(name = "parent_id")
    private ParentEntity parent;
}

@QFDefinitionClass(RelatedParent.class)
public class FilterRelatedParentEntityDef {
    @QFElement(value = "parent.subClassField", subClassMapping = SubclassAEntity.class, subClassMappingPath = "parent")
    private String subClassAField;
}
```

> **_IMPORTANT_**: On Hibernate 5, the filter will apply a _Inner Join_ on the subclassAEntity table and only data from SubclassA will be returned matching the filter if the field is on the *root*. 
> On Hibernate 6, it will apply a _Left outer Join_ if the field is on the *root*. Otherwise, it will apply always a _Inner Join_. You chan check the following tests:
> - Hibernate 5 [DiscriminatorJoinTest](https://github.com/acoboh/query-filter-jpa/blob/main/query-filter-jpa/src/test/java/io/github/acoboh/query/filter/jpa/processor/DiscriminatorJoinTest.java)
> - Hibernate 6 root field [DiscriminatorJoinTest](https://github.com/acoboh/query-filter-jpa/blob/main/query-filter-jpa-3/src/test/java/io/github/acoboh/query/filter/jpa/processor/DiscriminatorJoinTest.java)
> - Hibernate 6 related field [DiscriminatorRelatedJoinTest](https://github.com/acoboh/query-filter-jpa/blob/main/query-filter-jpa-3/src/test/java/io/github/acoboh/query/filter/jpa/processor/DiscriminatorRelatedJoinTest.java)