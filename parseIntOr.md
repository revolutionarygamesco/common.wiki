**parseIntOr** parses a string into an integer, returning either the number parsed or a fallback.

### Parameters

#### `str: string`

The string to parse.

### `fallback: number`

The number to use if parsing `str` fails.

### Returns

The integer parsed from `str`, or `fallback` if the parsing failed.

### Examples

```typescript
import { parseIntOr } from '@revolutionarygamesco/common'

parseIntOr('42', 0) // 42
parseIntOr('3.1415', 0) // 0
parseIntOr('forty-two', 0) // 0
```

### See also
* [parseFloatOr](./parseFloatOr)