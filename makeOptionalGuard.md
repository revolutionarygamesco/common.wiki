**makeOptionalGuard** is a method that returns a [type guard](https://www.typescriptlang.org/docs/handbook/advanced-types.html) that asserts that the candidate passed in is either the given element or `undefined`.

### Parameters

#### `singular: (candidate: unknown) => candidate is T`

A type guard that the optional guard will run against any defined element.

### Returns

A type guard that asserts that the candidate passed to it either passes the `singular` type guard passed to it or is `undefined`.

### Examples

```typescript
import { isNumber, isString, makeOptionalGuard } from '@revolutionarygamesco/common'

// This is literally how we define our isOptionalNumber method.
const isOptionalNumber: (
  candidate: unknown
) => candidate is number | undefined = makeOptionalGuard(isNumber)


// This is literally how we define our isOptionalString method.
const isOptionalString: (
  candidate: unknown
) => candidate is string | undefined = makeOptionalGuard(isString)

```

### See also

* [isOptionalBoolean](./isOptionalBoolean)
* [isOptionalDate](./isOptionalDate)
* [isOptionalNumber](./isOptionalNumber)
* [isOptionalObject](./isOptionalObject)
* [isOptionalString](./isOptionalString)