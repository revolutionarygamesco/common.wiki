**trimmedSplit** splits a string and trims any excess whitespace from each element.

### Parameters

#### `str: string`

The string you’d like to split.

#### `delimiter: string`

The delimiter you’d like to split the string on (often `,` or `;`).

### Returns

An array of strings; the original string, split on the delimiter (as with `str.split(delimiter)`, but with each string stripped of any initial or ending whitespace (as with `str.trim()`).

### Examples

```typescript
import { trimmedSplit } from '@revolutionarygamesco/common'

trimmedSplit('a, b, c') // ['a', 'b', 'c']
trimmedSplit('  wild   , random   ,   commas    !  ') // ['wild', 'random', 'commas    !']
```