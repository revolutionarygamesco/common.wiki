**unescapeJSONPointer** reverses [escapeJSONPointer](./escapeJSONPointer).

#### `escaped: string`

The escaped pointer.

### Returns

A `PropertyKey` with the escape transformations reversed.

### Examples

```typescript
import { unescapeJSONPointer, escapeJSONPointer } from '@revolutionarygamesco/common'

unescapeJSONPointer('test') // test
unescapeJSONPointer('42') // '42'
unescapeJSONPointer('a~1b') // 'a/b'
unescapeJSONPointer('a~0b') // 'a~b'
unescapeJSONPointer('~0~1') // '~/'

```

### See also

* [escapeJSONPointer](./escapeJSONPointer)