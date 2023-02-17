## Description

Futures are a control structure similar to [Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise). Like Promises, Futures represent the value arising from the success or failure of an asynchronous operation (I/O). The `Future` class we use in our projects is a thin wrapper over futures from [Fluture](https://github.com/fluture-js/Fluture). 

### Why futures instead of Promises?

#### Pros

- Type-safe errors: Promise have type `Promise<T>`. What is the error type then, when something goes wrong? it's impossible to say. When you capture errors (try/catch or promise.catch,), the err value has type `any` (typically, it will be an instance of `Error`, but it could be anything).

- Cancellable: Futures can be cancelled. Promises cannot be cancelled once defined (it does not matter if the value if read or no).

#### Cons

- We cannot use `async`/`await`, so we have at least one extra indentation level.

### Differences with Promises

- A JS Promise is executed when defined, not when the value is read. Futures are only executed when the command `run` (`fork` in fluture is called)`

- Unlike Promises, a future `rnu` forces the programmer to specify what to do if the computation ends in an error. 

### Typical usages

- Create success values: `Promise.resolve(1)` -> `Future.success(1)`

- Create error values: `Promise.reject("Some error")` -> `Future.error("Some error")`

- Map to values: `Promise.resolve(1).then(x => 2+x)` -> `Future.resolve(1).map(x => 2+x)`

- Map to futures: `Promise.resolve(1).then(x => Promise.resolve(2+x))` -> `Future.resolve(1).flatMap(x => Future.resolve(2+x))`

- Parallel execution: `Promise.all(promises)` -> `Future.parallel(futures)`

- Sequential execution: `Future.sequential(futures)`

- Run two futures in parallel: `Future.join2(Future.success(1), Future.success("2")).map(([n, s] => n + parseInt(s))`. 

- Run N futures in parallel using an object as structure: 

```Future.joinObj({
  n: Future.success(1),
  s: Future.success("2"),
}).map(({n, s} => n + parseInt(s))``` 