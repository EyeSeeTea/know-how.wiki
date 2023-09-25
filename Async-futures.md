## Description

Futures are a control structure similar to [Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise). Like Promises, Futures represent a value arising from the success or failure of an asynchronous operation (I/O). The `Future` class we use in our projects is a thin wrapper over futures from [Fluture](https://github.com/fluture-js/Fluture) or [real-cancellable-promises](https://github.com/srmagura/real-cancellable-promise). 

### Why futures instead of Promises?

- Type-safe errors: Promise have type `Promise<T>`, so there is no explicit error type. When you capture errors (`try/catch` or `promise.catch`), the error value is unknown. Typically, it will be an instance of `Error`, but it could be anything. Futures have type `Future<Error, Data>` instead.

- Futures can be cancelled. Promises cannot be cancelled once defined.

### Cons

- We cannot use `async`/`await` anymore, so we have at least one extra indentation level (typically, a chain of `map`/`flatMap` calls). Check `Async.block` for the real-cancellable-promise backedn.

### Differences with Promises

- A JS Promise is executed when defined, not when the value is read. Futures are only executed when the command `run` is executed.

- Unlike Promises, when consuming a future (`future.run(onSuccess, onError)`), the programmer is forced to always write the error branch. 

### Typical usages

|                                                           | Promise                                                                                       | Future                                                                                                                                                         |
|-----------------------------------------------------------|-----------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Success value                                             | Promise.resolve(1)                                                                            | Future.success(1)                                                                                                                                              |
| Error value                                               | Promise.reject("Some error")<br>throw "Some error"                                            | Future.error("Some error")                                                                                                                                    |
| Execute                                                   | promise<br>    .then(value => console.log(value))<br>    .catch(error => console.error(error) | future.run(<br>  value => console.log(value), <br>  error => console.error(error)<br>)                                                                         |
| Convert the value<br>within the async                     | Promise.resolve(1).then(x => 2+x)                                                             | Future.success(1).map(x => 2+x)                                                                                                                                |
| Convert the value<br>within the async to<br>another async | Promise.resolve(1)<br>    .then(x => Promise.resolve(2+x))                                    | Future.success(1)<br>     .flatMap(x => Future.success(2+x))                                                                                                   |
| Parallel execution<br>(same async type)                   | Promise.all(promises)                                                                         | Future.parallel(futures)                                                                                                                                       |
| Sequential execution<br>(same async type)                 | -                                                                                             | Future.sequential(futures)                                                                                                                                     |
| Run two futures (of<br>any type) in parallel              | -                                                                                             | Future.join2(<br>    Future.success(1),<br>    Future.success("2")<br>).map(([n, s] => n + parseInt(s))                                                        |
| Run N tagged futures<br>(of any type) in<br>parallel      | -                                                                                             | const value3$ = Future.joinObj({<br>  number: Future.success(1),<br>  string: Future.success("2"),<br>}).map(({ number, string } => number + parseInt(string)) |

### Cancellable effects with React

https://github.com/EyeSeeTea/predictor-extended-app/blob/main/src/webapp/hooks/useCallbackEffect.ts