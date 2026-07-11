**makeStringUnionGuard** is a method that returns a [type guard](https://www.typescriptlang.org/docs/handbook/advanced-types.html) that asserts that the candidate is a member of a given string union (_see_ [makeStringUnion](./makeStringUnion)).

### Parameters

#### `values: readonly T[]`

The values of your string union.

### Returns

A type guard that asserts that the candidate passed to it is a member of the string union.

### Examples

```typescript
import { makeStringUnion, makeStringUnionGuard } from '@revolutionarygamesco/common'

const testTypes = makeStringUnion('a', 'b', 'c')
type TestType = typeof testTypes[number]
const isTestType = makeStringUnionGuard<TestType>(testTypes)

isTestType('a') // true
isTestType('b') // true
isTestType('c') // true
isTestType('d') // false
isTestType('hello!') // false
isTestType(42) // false
isTestType(testTypes) // false because that's an array — `TestType[]`, not `TestType`
```

### See also

* [makeStringUnion](./makeStringUnion)