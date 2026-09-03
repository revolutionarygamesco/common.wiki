**isOptionalBoolean** is a [type guard](https://www.typescriptlang.org/docs/handbook/advanced-types.html) that lets Typescript know that the variable passed in is either a `boolean` or `undefined`.

> [!NOTE]  
> This is just a wrapper for [makeOptionalGuard](./makeOptionalGuard) with [isBoolean](./isBoolean).

### Parameters

#### `candidate: unknown`

Supply any variable to test if it’s either a `boolean` or `undefined`.

### Returns

A type predicate for a boolean (`candidate is boolean | undefined`).

### Examples

```typescript
import { isOptionalBoolean } from '@revolutionarygamesco/common'

isOptionalBoolean(true) // true
isOptionalBoolean(false) // true
isOptionalBoolean(undefined) // true
isOptionalBoolean(1 + 1 === 2) // true
isOptionalBoolean('true') // false
isOptionalBoolean('undefined') // false
isOptionalBoolean(0) // false
isOptionalBoolean({ a: true }) // false
```