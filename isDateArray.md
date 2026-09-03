**isDateArray** is a [type guard](https://www.typescriptlang.org/docs/handbook/advanced-types.html) that lets Typescript know that the variable passed in is an array of `Date` objects (`Date[]`).

> [!NOTE]  
> This is just a wrapper for [makeArrayGuard](./makeArrayGuard) with [isDate](./isDate).

### Parameters

#### `candidate: unknown`

Supply any variable to test if it’s an array of `Date` objects (`Date[]`) or not.

### Returns

A type predicate for an array of `Date` objects (`candidate is Date[]`).

### Examples

```typescript
import { isDateArray } from '@revolutionarygamesco/common'

isDateArray([new Date(), Date.now(), Date.parse('1970-01-01T00:00:00Z')]) // true
isDateArray([]) // true
isDateArray([new Date(), Date.now().getTime()]) // false
isDateArray(new Date()) // false
isDateArray({ a: new Date() }) // false
```