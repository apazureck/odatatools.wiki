## ES6 async await shim for ES5/3

Since typescript 2.1 an [async await shim is supported](https://blog.mariusschulz.com/2016/12/09/typescript-2-1-async-await-for-es3-es5). These settings in `tsconfig.json` worked for me so far:

```json
"compilerOptions": {
        "target": "es5",
        "module": "commonjs",
        "lib": ["dom", "es2015.promise", "es5"]
    }
```

## Get

To get odata entries just create a new instance of your proxy class and call the get function. This will return all entries in your entity set. You can call this using async await or the then callback.

**Example using await:**

```typescript
let comm = new MovieProxy("http://localhost:2200/moviedb", "Testproxy");
let result = await comm.Addresses.Get();
```

**Example using .then():**

```typescript
let comm = new MovieProxy("http://localhost:2200/moviedb", "Testproxy");
  let result = comm.Addresses.Get().then((val) => {
    // Your callback here
  });
```

This works for all methods. 

### Single entry

### Query Options

## Post

## Put

## Patch

## Delete