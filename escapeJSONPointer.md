**escapeJSONPointer** escapes a JSON pointer (see [RFC 6901](https://www.rfc-editor.org/info/rfc6901/) for details).

#### `pointer: PropertyKey`

The pointer you’d like to escape.

### Returns

The pointer, properly escaped as per RFC 6901.

### Examples

```typescript
import { escapeJSONPointer } from '@revolutionarygamesco/common'

escapeJSONPointer('test') // test
escapeJSONPointer(42) // '42'
escapeJSONPointer('a/b') // 'a~1b'
escapeJSONPointer('a~b') // 'a~0b'
escapeJSONPointer('~/') // '~0~1'
```

### See also

* [unescapeJSONPointer](./unescapeJSONPointer)