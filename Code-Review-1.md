## In User Registration
- can use onChange in the form, not in each input and will work fine

## Utils
- could probably use lodash to so the sorting and make into array, they should have some stuff for this

## SASS
- should take webpack and learn how to use the module loaders, has one for js, should have for SCSS files, loader should pipe through sass loader, and css loader and something else maybe, look up some tuts
- instead of index.html having link to stylesheet se can get rid of it
- in app main.jsx we will be able to import the css from assets or wherever you put it
- will see you depend on this and when loaded it will pipe through the scss converter and it will be put to the bundle.js 
- or in webpack will have plugin css.file or something that concatenates them into a new css file and puts in distribution file
- this way webpack will take care of everything and all our necessary things are available to the public

## Seed file
- could use some seed file async, if they do not need to be done sequentially they shouldn't really be strictly sequential, could speed up db seed times
  - not really an issue unless the db is taking a long time to seed

```
async function syncDb(){
  await db.sync({force: true})
  const [users, products] = await Promise.all(seedUsers(), seedProducts())
  const [reviews, orders] = await Promise.all(seedReviews(), seedOrders())
  const orderProducts = await seedOrderProducts()
```

async says that you can use await and return a promise, write normal synchronous code and whenever you are doing something that would be async you just say await at the beginning

must be using Node 7.7.0 to use await and async

can add to npm package under "engines" to use "node": ">=7.7.0"

could be used in the orders route for adding an product to an order

equal
eql
deep.equal

