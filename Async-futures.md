## Description

Futures are a control structure similar to [Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise). Like Promises, Futures represent the value arising from the success or failure of an asynchronous operation (I/O). The `Future` class we use in our projects is a thin OOP wrapper over futures from [Fluture](https://github.com/fluture-js/Fluture). 

### Why futures instead of Promises?

- Type-safe errors: Promise have type `Promise<T>`, there is no explicit error type. When you capture errors (`try/catch` or `promise.catch`), the error value has type `any` (typically, it will be an instance of `Error`, but it could be anything). Futures have type `Future<Error, Data>` (typically, aliased as `type FutureData<Data> = Future<string, Data>`)

- Futures can be cancelled. Promises cannot be cancelled once defined.

### Cons

- We cannot use `async`/`await` anymore, so we have at least one extra indentation level (typically, a chain of `map`/`flatMap` calls).

### Differences with Promises

- A JS Promise is executed when defined, not when the value is read. Futures are only executed when the command `run`.

- Unlike Promises, when consuming a future (`future.run(onSuccess, onError)`), the programmer is forced to always write the error branch. 

### Typical usages

- Create a success value: `Promise.resolve(1)` -> `Future.success(1)`

- Create an error value: `Promise.reject("Some error")` OR `throw "Some error"` -> `Future.error("Some error")`

- Execute a future: `Promise.resolve(1).then(value => console.log(value)).catch(error => console.error(error)` -> `Future.success(1).run(value => console.log(value), error => console.error(error))`.

- Convert the value within the async: `Promise.resolve(1).then(x => 2+x)` -> `Future.success(1).map(x => 2+x)`

- Convert the value within the async to another async: `Promise.resolve(1).then(x => Promise.resolve(2+x))` -> `Future.success(1).flatMap(x => Future.success(2+x))`

- Parallel execution (same async type): `Promise.all(promises)` -> `Future.parallel(futures)`

- Sequential execution (same async type): `Future.sequential(futures)`

- Run two futures (of any type) in parallel: `Future.join2(Future.success(1), Future.success("2")).map(([n, s] => n + parseInt(s))`. 

- Run N tagged futures (of any type) in parallel: 

```
const value3$ = Future.joinObj({
  number: Future.success(1),
  string: Future.success("2"),
}).map(({ number, string } => number + parseInt(string))
```

### Cancellable effects with React

https://github.com/EyeSeeTea/predictor-extended-app/blob/main/src/webapp/hooks/useCallbackEffect.ts