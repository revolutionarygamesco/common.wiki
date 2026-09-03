**getAllPartials** returns an array of every possible partial of a `Record` object.

### Parameters

#### `full: T extends object`

The original object.

### Returns

An array of every possible partial of `full`.

### Examples

```typescript
import { getAllPartials } from '@revolutionarygamesco/common'

getAllPartials({ a: 1, b: 2, c: 3 })
/**
 * [
 *   {},
 *   { a: 1 },
 *   { b: 2 },
 *   { c: 3 },
 *   { a: 1, b: 2 },
 *   { b: 2, c: 3 },
 *   { a: 1, c: 3 },
 *   { a: 1, b: 2, c: 3 }
 * ]
 **/
```