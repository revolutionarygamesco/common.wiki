**hasOnly** returns `true` if the object `obj` contains no properties besides those listed in `properties`.

### Parameters

#### `obj: Record<string, unknown>`

The object to inspect.

#### `properties: string[]`

The properties to check for.

### Returns

`true` if `obj` contains only properties listed in `properties` and no others, or `false` if it does not.

### Examples

```typescript
import { hasOnly } from '@revolutionarygamesco/common'

hasOnly({ a: 1, b: 2 }, ['a']) // false
hasOnly({ a: 1, b: 2 }, ['a', 'b']) // true
hasOnly({ a: 1, b: 2 }, ['a', 'b', 'c']) // true
```

### See also
* [hasAll](./hasAll)
* [hasExactly](./hasExactly)