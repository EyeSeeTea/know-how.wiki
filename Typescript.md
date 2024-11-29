## Tutorials

* Clean code Typescript: https://labs42io.github.io/clean-code-typescript/

* Interactive middle-advanced tutorial: https://type-level-typescript.com/

* Timeline of a React Component With Hooks: https://julesblom.com/writing/react-hook-component-timeline

## Style guide

It's a JavaScript guide, but it mostly applies to Typescript:

https://github.com/ryanmcdermott/clean-code-javascript

### Functional programming:

https://github.com/ryanmcdermott/clean-code-javascript#avoid-side-effects-part-1

https://github.com/ryanmcdermott/clean-code-javascript#favor-functional-programming-over-imperative-programming

Note that it's not always followed in the guide, for example:

    https://github.com/ryanmcdermott/clean-code-javascript#remove-duplicate-code
    https://github.com/ryanmcdermott/clean-code-javascript#use-method-chaining

The last method chaining code is OK to use in an imperative API (i.e: cypress), but on standard models, let's better use immutable classes (methods return new instances, do not update it in-place).

### To avoid huge classes

https://github.com/ryanmcdermott/clean-code-javascript#prefer-composition-over-inheritance

## Some Misc libraries

### Generic helpers

https://github.com/ivivona/type-ts

### Validations for JSON objects

[preferred] https://gigobyte.github.io/purify/utils/Codec/

https://github.com/colinhacks/zod