(in progress)

## Writing Queries

An easy way to write queries is using `qs`.  
Include this in your file: `import qs from 'qs';`  



### The fields available currently to use are `fields`, `filters`, and `sort`.

Note: only $eq is currently supported on the main branch

| Operator | Description |
| -------- | ----------- |
| $eq      | =           |
| $lt      | <           |
| $lte     | <=          |
| $gt      | >           |
| $gte     | >=          |