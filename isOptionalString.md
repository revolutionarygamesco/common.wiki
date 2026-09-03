**isOptionalString** is a [type guard](https://www.typescriptlang.org/docs/handbook/advanced-types.html) that lets Typescript know that the variable passed in is either a `string` or `undefined`.

> [!NOTE]  
> This is just a wrapper for [makeOptionalGuard](./makeOptionalGuard) with [isString](./isString).

### Parameters

#### `candidate: unknown`

Supply any variable to test if it’s either a `string` or `undefined`.

### Returns

A type predicate for a string (`candidate is string | undefined`).

### Examples

```typescript
import { isOptionalString } from '@revolutionarygamesco/common'

isOptionalString('hello!') // true
isOptionalString(undefined) // true
isOptionalString(42) // false
isOptionalString(['hello!']) // false
isOptionalString({ a: 'hello!' }) // false
```