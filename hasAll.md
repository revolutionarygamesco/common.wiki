**hasAll** returns `true` if the object `obj` contains all of the fields listed in `properties`.

### Parameters

#### `obj: Record<string, unknown>`

The object to inspect.

#### `properties: string[]`

The properties to check for.

### Returns

`true` if `obj` contains all of the properties in `properties`, or `false` if it does not.

### Examples

```typescript
import { hasAll } from '@revolutionarygamesco/common'

hasAll({ a: 1, b: 2 }, ['a']) // true
hasAll({ a: 1, b: 2 }, ['a', 'b']) // true
hasAll({ a: 1, b: 2 }, ['a', 'b', 'c']) // false
```

### See also
* [hasOnly](./hasOnly)
* [hasExactly](./hasExactly)