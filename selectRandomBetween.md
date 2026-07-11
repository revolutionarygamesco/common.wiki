**selectRandomBetween** returns a random integer between two integers.

### Parameters

#### `min: number`

The lowest possible integer that can be returned.

#### `max: number`

The highest possible integer that can be returned.

### Returns

A random integer between `min` and `max` (inclusive).

### Examples

```typescript
import { selectRandomBetween } from '@revolutionarygamesco/common'

selectRandomBetween(1, 1) // Will always be 1
selectRandomBetween(1, 3) // Could be 1, 2, or 3
```