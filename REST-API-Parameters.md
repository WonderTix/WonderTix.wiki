(in progress)

## Filtering

| Operator     | Description |
| ------------ | ----------- |
| $eq          | =           |
| $lt          | <           |
| $lte         | <=          |
| $gt          | >           |
| $gte         | >=          |
| $startsWith  | Starts with |
| $endsWith    | Ends with   |
| $contains    | Contains    |


### Find contacts with the name 'John Doe'.

The endpoint we want would be  
`/api/contacts?filters[custname][$eq]=John Doe`  

Alternatively you can generate the parameter string (the part after the '?') using the method below.  

```
import qs from 'qs';

const query = qs.stringify(
    {
        filters: {
            custname: {
                $eq: 'John Doe'
            }
        }
    },
    {
        encodeValuesOnly: true,
    }
);

/* query === 'filters[custname][$eq]=John%20Doe' */
```

## Sorting

Sorting can be done ascending (asc) or descending (desc).

#### Sort contacts by id ascending
The endpoint we want for this query would be  
`/api/contacts?sort[id]=asc`

Using qs
```
import qs from 'qs';

const query = qs.stringify(
    {
        sort: {
            id: 'asc'
        }
    },
    {
        encodeValuesOnly: true,
    }
);

/* query === 'sort[id]=asc' */
```

## Choosing fields
If necessary, you can also query specific fields in a table instead of all of them.

### Return id, custname, and vip status from contacts.
The endpoint to get this would be  
`/api/contacts?fields[0]=id&fields[1]=custname&fields[2]=vip`

Or using qs
```
import qs from 'qs';

const query = qs.stringify(
    {
        fields: ['id', 'custname', 'vip']
    },
    {
        encodeValuesOnly: true,
    }
);

/* query === 'fields[0]=id&fields[1]=custname&fields[2]=vip' */
```

## Using multiple parameters
If using more than one parameter, separate them by an `&`. Any combination of parameters can be used in any order.  
  
For example:  
`/api/contacts?sort[custname]=desc&filters[vip][$eq]=true&filters[id][$gt]=5`

Or using qs
```
import qs from 'qs';

const query = qs.stringify(
    {
        sort: {
            custname: 'desc'
        }
    },
    {
        filters: {
            vip: {
                $eq: 'true'
            },
            id: {
                $gt: '5'
            }
        }
    },
    {
        encodeValuesOnly: true,
    }
);
```