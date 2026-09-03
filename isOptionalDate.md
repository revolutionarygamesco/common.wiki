**isOptionalDate** is a [type guard](https://www.typescriptlang.org/docs/handbook/advanced-types.html) that lets Typescript know that the variable passed in is either a `Date` or `undefined`.

> [!NOTE]  
> This is just a wrapper for [makeOptionalGuard](./makeOptionalGuard) with [isDate](./isDate).

### Parameters

#### `candidate: unknown`

Supply any variable to test if it’s either a `Date` or `undefined`.

### Returns

A type predicate for a string (`candidate is Date | undefined`).

### Examples

```typescript
import { isOptionalDate } from '@revolutionarygamesco/common'

isOptionalDate(Date.now()) // true
isOptionalDate(undefined) // true
isOptionalDate(42) // false
isOptionalDate('1970-01-01T00:00:00Z') // false
isOptionalDate({ a: new Date() }) // false
```