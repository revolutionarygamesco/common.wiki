**isNumberArray** is a [type guard](https://www.typescriptlang.org/docs/handbook/advanced-types.html) that lets Typescript know that the variable passed in is an array of numbers (`number[]`).

> [!NOTE]  
> This is just a wrapper for [makeArrayGuard](./makeArrayGuard) with [isNumber](./isNumber), so the same caveat that `isNumber` rejects `NaN` also applies to `isNumberArray`.

### Parameters

#### `candidate: unknown`

Supply any variable to test if it’s an array of numbers (`number[]`) or not.

### Returns

A type predicate for an array of numbers (`candidate is number[]`).

### Examples

```typescript
import { isNumberArray } from '@revolutionarygamesco/common'

isNumberArray([1, 2, 3]) // true
isNumberArray([Infinity]) // true
isNumberArrat([1, 2, 3, NaN]) // false
isNumberArray(42) // false
isNumberArray('hello!') // false
isNumberArray({ a: 1 }) // false
```