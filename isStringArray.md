**isStringArray** is a [type guard](https://www.typescriptlang.org/docs/handbook/advanced-types.html) that lets Typescript know that the variable passed in is an array of strings (`string[]`).

> [!NOTE]  
> This is just a wrapper for [makeArrayGuard](./makeArrayGuard) with [isString](./isString).

### Parameters

#### `candidate: unknown`

Supply any variable to test if it’s an array of strings (`string[]`) or not.

### Returns

A type predicate for an array of strings (`candidate is string[]`).

### Examples

```typescript
import { isStringArray } from '@revolutionarygamesco/common'

isStringArray(['hello!']) // true
isStringArray([]) // true
isStringArray('hello!') // false
isStringArray(['hello!', 42]) // false
isStringArray({ a: 'hello!' }) // false
isStringArray(42) // false
```