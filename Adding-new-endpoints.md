Using donations as an example

## Create any services you will need
For example in `donations.service.ts` the following code is used to return all of the data from the donations table.  
The `buildQuery` function can also be used on any `findAll` to filter its contents.
```
export const findAll = (params?: QueryAttr) => {
  //const myQuery = 'SELECT * FROM donations';
  const myQuery = buildQuery('donations', params);
  return pool.query(myQuery);
};
```

## Create the router and endpoints
In `donations.router.ts` we create and export a `donationsRouter` which is made using the express function `Router()`.
We also import any services we will need to use.
```
import { Router } from 'express';
import { findAll } from './donations.service';

export const donationsRouter = Router();
```

Then we add the endpoint for where we want to access our information. Here is an example for a GET request using findAll.  

```
donationsRouter.get('/', async (req, res) => {
  try {
    const donations = await findAll(req.query);
    res.status(200).send(donations.rows);
  } catch (err: any) {
    res.status(500).send(err.message);
  }
});
```

## Connect the router to the server
The last step is to import our router to `server.ts` and tell the server to use this router at a specific endpoint.
```
import { donationsRouter } from './api/donations/donations.router';

...

app.use('/api/donations', donationsRouter);
```
