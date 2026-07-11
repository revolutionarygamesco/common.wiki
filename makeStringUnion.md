**makeStringUnion** takes an array of strings and creates a [string union](https://www.typescriptlang.org/docs/handbook/unions-and-intersections.html) from them.

> [!TIP]
> [Typescript Enums](https://www.typescriptlang.org/docs/handbook/enums.html) are great for providing hinting in your IDE, but Typescript can have a hard time telling that a `string` is a valid enumerated value. The simple fact that the strings match won’t suffice. With string unions, we can get all of the IDE hinting of enums plus type guards and an array of valid values that we can use. See _Examples_ below.

### Parameters

#### `...values: T[]`

The values to make your string union from.

### Returns

A new string union.

### Examples
```typescript
import { makeStringUnion } from '@revolutionarygamesco/common'

const testTypes = makeStringUnion('a', 'b', 'c') // ['a', 'b', 'c'] as readonly string[]
type TestType = typeof testTypes[number]

const a: TestType = 'a'
const d: TestType = 'd' // Your IDE and Typescript compiler will call this out as invalid
```

### See also

* [makeStringUnionGuard](./makeStringUnionGuard)