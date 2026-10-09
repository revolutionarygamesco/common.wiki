**getNestedValue** returns a nested value from within an object.

### Parameters

#### `obj: Record<string, unknown>`

The object you’d like to fetch a value from.

### `path: string`

The dot-separated path to find the value.

### Returns

The value if it exists, or `undefined` if it cannot be found.

### Examples

```typescript
import { getNestedValue } from '@revolutionarygamesco/common'

const obj = {
  a: {
    b: {
      c: 42
    }
  }
}

getNestedValue(obj, 'a.b.c') // 42
getNestedValue(obj, 'a.b') // { c: 42 }
getNestedValue(obj, 'a') // { b: { c: 42 } }
getNestedValue(obj, 'b') // undefined
getNestedValue(obj, 'b.c') // undefined
```