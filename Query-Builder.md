# Query Builder Documentation (in progress)

## Enable usage on endpoints
In order to use the query builder, you must include the function `buildQuery()` and the type `QueryAttr`.  

Example:  
```import { buildQuery, QueryAttr } from <path to query-builder.ts>```

### buildQuery()
The function takes 2 arguments. The name of the table to be queried as a string, and a QueryAttr object.

## How to query

### The fields available currently to use are `fields`, `filters`, and `sort`.

Note: only $eq is currently supported on the main branch

| Operator | Description |
| -------- | ----------- |
| $eq      | =           |
| $lt      | <           |
| $lte     | <=          |
| $gt      | >           |
| $gte     | >=          |