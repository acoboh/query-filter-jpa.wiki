Once you have your service with the **Query Filter** enabled, you can start using **RHS Colon** and **LHS Brackets** standards to filter data effectively.

Following the OpenAPI documentation, you have several options to filter on each field. 

## Allowed operations

- **eq**: Equals
- **ne**: Not equals
- **gt**: Greater than
- **gte**: Greater or equal than
- **lt**: Less than
- **lte**: Less or equal than
- **btw**: Between two parameters
- **like**: Like for strings _(It performs a like '%?%')_
- **nlike**: Not like for strings _(It performs a not like '%?%')_
- **rlike**: Regular like for strings _(It performs a like '?')_
- **starts**: Starts with for strings _(It performs a like '?%' )_
- **ends**: Ends with _(It performs a like '%?')_
- **in**: IN (in operator of SQL)
- **nin**: Not IN (not it operator of SQL)
- **null**: Is null (is null or is not null. The value must be `false` or `true`)
- **ovlp**: Overlap _(for PostgreSQL arrays)_
- **novlp**: Not overlap _(for PostgreSQL arrays)_
- **containedBy**: Contained by _(for PostgreSQL arrays)_
- **notContainedBy**: Not contained by _(for PostgreSQL arrays)_

## RHS Colon

The syntax of this standard is the following one:

```log
<field>=<operation>:<value>
```

An example could be:

```log
author=eq:acobo
```

The filter will produce an SQL query like:

```sql
SELECT * FROM posts WHERE author = 'acobo'
```

You can use other operations. Examples:

- `avgNote=gte:5`
- `postType=ne:VIDEO`

> **_NOTE_**: If you are using QFMultiParam, you can avoid the eq operation because it will be applied by default.
> Example: `author=eq:acobo` will be the same as `author=acobo`.

## LHS Brackets

### For QFParam

The syntax of this standard is the following one:

```log
<field>[<operation>]=<value>
```

An example could be:

```log
author[eq]=acobo
```

The filter will produce an SQL query like:

```sql
SELECT * FROM posts WHERE author = 'acobo'
```

You can use other operations. Examples:

- `avgNote[gte]=5`
- `postType[ne]=VIDEO`

### For QFMultiParam

The syntax of this standard is the following one:

```log
<field>=[<operation>]<value>
```

An example could be:

```log
author=[eq]acobo
```

The filter will produce an SQL query like:

```sql
SELECT * FROM posts WHERE author = 'acobo'
```

You can use other operations. Examples:

- `avgNote=[gte]5`
- `postType=[ne]VIDEO`

> **_NOTE_**: If you are using QFMultiParam, you can avoid the eq operation because it will be applied by default.
> Example: `author=eq:acobo` will be the same as `author=acobo`.


## Sort results

If you want to sort, you can do it with the following syntax:

```log
sort=<direction><field>
```

The direction can be:

- **+**: For ascending direction
- **-**: For descending direction

An example could be:

```log
sort=+author
```

## Concatenate multiple filters

> **_NOTE_**: This is only allowed for `QFParam` filters.

If you want to concatenate multiple filters, you can easily do it with the `&` operator.

And example with **RHS Colon** could be:

```log
author=eq:acobo&avgNote=gte:5&sort=-avgNote
```

The same example with **LHS Brakets**:

```log
author[eq]=acobo&avgNote[gte]=5&sort=-avgNote
```

You can concatenate multiple sort operations. If you do that, the order is important

```log
sort=-avgNote&sort=+likes
```
```sql
order by avgNote desc, likes asc
```

If you change the order:

```log
sort=+likes&sort=-avgNote
```
```sql
order by likes asc, avgNote desc
```

## Array operations

You can filter with multiple fields on certain functions with all the values comma-separated. For example, you can use the operation **IN** with multiple values like this:

```log
author=in:Adrian,Cobo,Spring
```

The SQL generated will be:

```sql
WHERE author IN ('Adrian', 'Cobo', 'Spring')
```

You can use all the following functions if the selected field is *array typed*
- **eq**
- **ne**
- **gt**
- **gte**
- **lt**
- **lte**
- **in**
- **nin**
- **ovlp**
- **novlp**
- **containedBy**
- **notContainedBy**