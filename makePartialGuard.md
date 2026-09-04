**makePartialGuard** is a method that makes it easy to create a [type guard](https://www.typescriptlang.org/docs/handbook/advanced-types.html) for partials of a custom interface.

### Parameters

#### `shape: GuardShape<T>`

An object that provides a type guard for each item in an object.

### Returns

A type guard for any partial of the interface.

### Examples

```typescript
import { makePartialGuard, isNumber, isOptionalString, type GuardShape } from '@revolutionarygamesco/common'

interface Example {
  value: number
  label?: string
}

const exampleShape: GuardShape<Example> = {
  value: isNumber,
  label: isOptionalString
}

const isPartialExample: (candidate: unknown) => candidate is Partial<Example> = makePartialGuard<Example>(exampleShape)

isPartialExample({ value: 1, label: 'Hello!' }) // true
isPartialExample({ value: 2 }) // true
isPartialExample({}) // true
isPartialExample({ value: 'Hello!' }) // false
isPartialExample({ value: 3, label: 'Hello!', other: true }) // false
isPartialExample(4) // false
```

### See also
* [makeObjectGuard](./makeObjectGuard)