**isOptionalNumber** is a [type guard](https://www.typescriptlang.org/docs/handbook/advanced-types.html) that lets Typescript know that the variable passed in is either a `number` or `undefined`.

> [!NOTE]  
> This is just a wrapper for [makeOptionalGuard](./makeOptionalGuard) with [isNumber](./isNumber).

> [!WARNING]  
> `isOptionalNumber` returns `false` for `NaN`. _Usually_ this is even _more_ useful than a strict type check, but if you’re expecting `isOptionalNumber` to return `true` for `NaN`, this is an edge case to be aware of where we’ve optimized for how we write code for Revolutionary Games over what is strictly true to the language!

### Parameters

#### `candidate: unknown`

Supply any variable to test if it’s either a `number` or `undefined`.

### Returns

A type predicate for a number (`candidate is number | undefined`).

### Examples

```typescript
import { isOptionalNumber } from '@revolutionarygamesco/common'

isOptionalNumber(42) // true
isOptionalNumber(0) // true
isOptionalNumber(-1) // true
isOptionalNumber(Infinity) // true
isOptionalNumber(undefined) // true
isOptionalNumber(NaN) // false
isOptionalNumber('hello!') // false
isOptionalNumber('42') // false
isOptionalNumber({ a: 1 }) // false
isOptionalNumber([]) // false
```