**makeEnum** is a convenience wrapper for [makeStringUnionGuard](https://github.com/revolutionarygamesco/common/wiki/makeStringUnionGuard) and [selectRandomElement](https://github.com/revolutionarygamesco/common/wiki/selectRandomElement) that makes it easy for us to instantiate the pattern of string union “[enums](https://www.typescriptlang.org/docs/handbook/enums.html)” that we favor.

### Parameters

#### `values: readonly string[]`

The array of values to enumerate. **This must be declared `as const`!**

### Returns

An object with two methods: `guard` and `randomizer`.

#### `guard: (candidate: unknown) => candidate is T`

A type guard for the type being defined.

#### `randomizer: () => T`

A method that returns a randomly-selected option.

### Examples

```typescript
import { makeEnum } from '@revolutionarygamesco/common'

const options = ['a', 'b', 'c'] as const
export type TestOption = typeof options[number]
export const {
  guard: isTestOption,
  randomizer: selectRandomTestOption
} = makeEnum(options)
```