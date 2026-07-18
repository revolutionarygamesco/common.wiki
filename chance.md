**chance** returns a `boolean` based on the odds given.

### Parameters

#### `chances: number`

The chances of returning true (the _x_ in a “_x_ chances in _y_”; e.g., for “1 chance in 100,” _chances_ would be _1_).

_Default:_ `1`

#### `total: number`

The total possibilities (the _y_ in a “_x_ chances in _y_”; e.g., for “1 chance in 100,” _total_ would be _100_).

_Default:_ `100`

### Returns

A `boolean`, with the chances of the value being `true` or `false` being based on the odds provided.

### Examples

```typescript
import { chance } from '@revolutionarygamesco/common'

chance(1, 2) // This has a 50% chance of returning true, 50% chance of false
chance(50, 100) // Also 50/50
chance(1, 100) // This has a 1% chance of returning true, 99% chance of false
chance(7, 10) // This has a 70% chance of return true, 30% chance of returning false
```