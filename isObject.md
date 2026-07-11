**isObject** is a [type guard](https://www.typescriptlang.org/docs/handbook/advanced-types.html) that lets Typescript know that the variable passed in is an `object`.


> [!WARNING]  
> `isObject` returns `false` if given `null` or an array. _Usually_ this is even _more_ useful than a strict type check, but if you’re expecting `isObject` to return `true` for `null` or an array, this is an edge case to be aware of where we’ve optimized for how we write code for Revolutionary Games over what is strictly true to the language!

### Parameters

#### `candidate: unknown`

Supply any variable to test if it’s an `object` or not.

### Returns

A type predicate for an object (`candidate is object`).

### Examples

```typescript
import { isObject } from '@revolutionarygamesco/common'

isObject({ a: 1 }) // true
isObject({}) // true
isObject(null) // false
isObject([]) // false
isObject('hello!') // false
isObject(42) // false
```