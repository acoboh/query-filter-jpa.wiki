On some scenarios, you probably need to use the `subquery` property. It allows the used to execute the filter based on sub-queries.

# Example

The following example is a simplified version of users with many roles. The roles and users have `@ManyToMany` association.


Users entity:

```java
@Entity
public class UserModel {

	@Id
	private Long tsid;

	private String username;

	@JoinTable(
		name = "rel_users_roles",
		joinColumns = @JoinColumn(name = "user_id", nullable = false),
		inverseJoinColumns = @JoinColumn(name="role_id", nullable = false)
	)
	@ManyToMany
	private List<RoleModel> roles;

}
```

Roles entity:

```java
@Entity
public class RoleModel {

	@Id
	private Long tsid;

	private String rolename;

	@JoinTable(
		name = "rel_users_roles",
		joinColumns = @JoinColumn(name = "role_id", nullable = false),
		inverseJoinColumns = @JoinColumn(name="user_id", nullable = false)
	)
	@ManyToMany
	private List<UserModel> roles;

}
```

Query Filter definition

```java
@QFDefinitionClass(UserModel.class) // Select the entity related model
public class PostFilterDef {

	@QFElement("roles.rolename")
	private String rolename;

}
```

Now, the user wants to filter all users without the *rolename* **ADMIN**

```log
rolename=ne:ADMIN
```

The filter will generate the following SQL Query:

```sql
SELECT um FROM UserModel um 
	JOIN rel_users_roles rel ON rel.user_id = um.id
	JOIN RoleModel rm ON rel.role_id = rm.id
WHERE rm.rolename != 'ADMIN'
```

If we look closely, this query wouldn't be desirable as it would return the user even if they have the ADMIN role, given they have multiple roles. This is because when we perform the JOIN, we'll obtain N rows for each of the N roles and we'll only eliminate rows that aren't associated with the ADMIN role. Since what we want is to get users who don't have that role, we can achieve this using the enabled subquery option. This way, the problem would be solved

New Query Filter Definition:

```java
@QFDefinitionClass(UserModel.class) // Select the entity related model
public class PostFilterDef {

	@QFElement(value = "roles.rolename", subquery = true)
	private String rolename;

}
```

Now the same filter, will generate the following SQL query:

```sql
SELECT * FROM UserModel  
	WHERE id NOT IN ( 
		SELECT um.id FROM UserModel um
			JOIN rel_users_roles rel ON rel.user_id = um.id
			JOIN RoleModel rm ON rel.role_id = rm.id
		WHERE
			rolename = 'ADMIN'
	)
```

On this query, the roles are filtered on a nested sub-query and the result is the desired.