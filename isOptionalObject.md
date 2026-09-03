**isOptionalObject** is a [type guard](https://www.typescriptlang.org/docs/handbook/advanced-types.html) that lets Typescript know that the variable passed in is either an `object` or `undefined`.

> [!NOTE]  
> This is just a wrapper for [makeOptionalGuard](./makeOptionalGuard) with [isObject](./isObject).

> [!WARNING]  
> `isOptionalObject` returns `false` if given `null` or an array. _Usually_ this is even _more_ useful than a strict type check, but if you’re expecting `isOptionalObject` to return `true` for `null` or an array, this is an edge case to be aware of where we’ve optimized for how we write code for Revolutionary Games over what is strictly true to the language!

### Parameters

#### `candidate: unknown`

Supply any variable to test if it’s an `object` or `undefined`.

### Returns

A type predicate for an object (`candidate is object | undefined`).

### Examples

```typescript
import { isOptionalObject } from '@revolutionarygamesco/common'

isOptionalObject({ a: 1 }) // true
isOptionalObject({}) // true
isOptionalObject(undefined) // true
isOptionalObject(null) // false
isOptionalObject([]) // false
isOptionalObject('hello!') // false
isOptionalObject(42) // false
```