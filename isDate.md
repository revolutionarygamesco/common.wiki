**isDate** is a [type guard](https://www.typescriptlang.org/docs/handbook/advanced-types.html) that lets Typescript know that the variable passed in is a `Date`.

### Parameters

#### `candidate: unknown`

Supply any variable to test if it’s a `Date` or not.

### Returns

A type predicate for a number (`candidate is Date`).

### Examples

```typescript
import { isDate } from '@revolutionarygamesco/common'

isDate(new Date()) // true
isDate(Date.now()) // true
isDate(Date.parse('1970-01-01T00:00:00Z')) // true
isDate(Date.parse('nope')) // false
isDate(NaN) // false
isDate('hello!') // false
isDate('1970-01-01T00:00:00Z')) // false
isDate({ a: new Date() }) // false
isDate([]) // false
```