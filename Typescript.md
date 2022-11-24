## Tutorials

* Interactive middle-advanced tutorial: https://type-level-typescript.com/

* Timeline of a React Component With Hooks: https://julesblom.com/writing/react-hook-component-timeline

## Style guide

It's a Javascript guide, but it mostly applies to Typescript:

https://github.com/ryanmcdermott/clean-code-javascript

### Functions/methods with options:

https://github.com/ryanmcdermott/clean-code-javascript#function-arguments-2-or-fewer-ideally
https://github.com/ryanmcdermott/clean-code-javascript#set-default-objects-with-objectassign

Proposal for TS:

```typescript
function createMenu(options: { title: string, body: string, buttonText?: string }) {
  const { title, body, buttonText = "default button text"} = options
  ...
}
```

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

### Fix T | undefined for array[n] or obj.key 

In TS we get T, we'd like `T | undefined` (see https://github.com/Microsoft/TypeScript/issues/13778)

Fixed in 4.1: https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-1.html#checked-indexed-accesses---nouncheckedindexedaccess

### Validations for JSON objects

[preferred] https://gigobyte.github.io/purify/utils/Codec/

https://github.com/ostrowr/ts-json-validator

https://github.com/jquense/yup

https://github.com/colinhacks/zod

### Nested immutable

https://github.com/gcanti/monocle-ts

## Simple string template interpolation

Example:

```typescript
function interpolate(template: string, namespace: object): string {
    const names = Object.keys(namespace);
    const values = Object.values(namespace);
    try {
        return new Function(...names, `return \`${template}\`;`)(...values);
    } catch (err) {
        console.error(`Interpolate error.\nTemplate: ${template}`);
        throw err;
    }
}

const str = interpolate("x=${x}, y=${y}", { x: 1, y: 2 }) # "x=1, y=2"
```