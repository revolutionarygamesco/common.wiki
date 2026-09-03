**hasExactly** returns `true` if the object `obj` contains all of the propertieslisted in `properties` and no others.

> [!NOTE]
> This method returns the result of [hasAll](./hasAll) and [hasOnly](./hasOnly).

### Parameters

#### `obj: Record<string, unknown>`

The object to inspect.

#### `properties: string[]`

The properties to check for.

### Returns

`true` if `obj` contains all of the properties listed in `properties` and no others, or `false` if it does not.

### Examples

```typescript
import { hasExactly } from '@revolutionarygamesco/common'

hasExactly({ a: 1, b: 2 }, ['a']) // false
hasExactly({ a: 1, b: 2 }, ['a', 'b']) // true
hasExactly({ a: 1, b: 2 }, ['a', 'b', 'c']) // false
```

### See also
* [hasAll](./hasAll)
* [hasOnly](./hasOnly)