**isBooleanArray** is a [type guard](https://www.typescriptlang.org/docs/handbook/advanced-types.html) that lets Typescript know that the variable passed in is an array of boolean values (`boolean[]`).

> [!NOTE]  
> This is just a wrapper for [makeArrayGuard](./makeArrayGuard) with [isBoolean](./isBoolean).

### Parameters

#### `candidate: unknown`

Supply any variable to test if it’s an array of boolean values (`boolean[]`) or not.

### Returns

A type predicate for an array of boolean values (`candidate is boolean[]`).

### Examples

```typescript
import { isBooleanArray } from '@revolutionarygamesco/common'

isBooleanArray([true, true, false]) // true
isBooleanArray([true, true, 0]) // false
isBooleanArray('hello!') // false
isBooleanArray({ a: true }) // false
```