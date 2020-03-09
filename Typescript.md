## Style guide

It's a Javascript guide, but it mostly applies to Typescript also:

https://github.com/ryanmcdermott/clean-code-javascript

### Functions/methods with options:

https://github.com/ryanmcdermott/clean-code-javascript#function-arguments-2-or-fewer-ideally
https://github.com/ryanmcdermott/clean-code-javascript#set-default-objects-with-objectassign

Proposal for TS:

```
function createMenu(options: { title: string, body: string, buttonText?: string }) {
  const { title, body, buttonText = "default button text"} = options
  ...
}
```

### Functional programming:

Very important:

https://github.com/ryanmcdermott/clean-code-javascript#avoid-side-effects-part-1
https://github.com/ryanmcdermott/clean-code-javascript#favor-functional-programming-over-imperative-programming

Note that it's not always followed in the guide, for example here:

    https://github.com/ryanmcdermott/clean-code-javascript#remove-duplicate-code
    https://github.com/ryanmcdermott/clean-code-javascript#use-method-chaining

The last method chaining code is OK to use in an imperative API (example: cypress), but on standard models, use immutable classes (methods return new objects, do not update in-place).

### To avoid huge classes

https://github.com/ryanmcdermott/clean-code-javascript#prefer-composition-over-inheritance

## Some Misc libraries

### Type helpers para Typescript: 

https://github.com/ivivona/type-ts

### Fix for array[n] o obj.key 

To get `Result | undefined`.

https://github.com/danielnixon/total-functions/

### Validations for JSON objects

https://github.com/ostrowr/ts-json-validator

### Nested immutable access/modification 

* Set on nested structures: Lenses (complex): https://github.com/gcanti/monocle-ts
* Set on nested structures: Set (simple): https://github.com/GhystonSoftware/object-immutable-set