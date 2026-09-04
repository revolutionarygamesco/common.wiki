**makeObjectGuard** is a method that makes it easy to create a [type guard](https://www.typescriptlang.org/docs/handbook/advanced-types.html) for a custom interface.

### Parameters

#### `shape: GuardShape<T>`

An object that provides a type guard for each item in an object.

### Returns

A type guard for the interface.

### Examples

```typescript
import { makeObjectGuard, isNumber, isOptionalString, type GuardShape } from '@revolutionarygamesco/common'

interface Example {
  value: number
  label?: string
}

const exampleShape: GuardShape<Example> = {
  value: isNumber,
  label: isOptionalString
}

donst isExample: (candidate: unknown) => candidate is Example = makeObjectGuard<Example>(exampleShape)

isExample({ value: 1, label: 'Hello!' }) // true
isExample({ value: 2 }) // true
isExample({}) // false
isExample({ value: 'Hello!' }) // false
isExample({ value: 3, label: 'Hello!', other: true }) // false
isExample(4) // false
```

### See also
* [makePartialGuard](./makePartialGuard)