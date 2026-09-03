**parseFloatOr** parses a string into a float, returning either the number passed or a fallback.

### Parameters

#### `str: string`

The string to parse.

### `fallback: number`

The number to use if parsing `str` fails.

### Returns

The float parsed from `str`, or `fallback` if the parsing failed.

### Examples

```typescript
import { parseFloatOr } from '@revolutionarygamesco/common'

parseFloatOr('3.1415', 3.2) // 3.1415
parseFloatOr('π', 3.2) // 3.2
```

### See also
* [parseIntOr](./parseIntOr)