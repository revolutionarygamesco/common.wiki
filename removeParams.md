**removeParams** removes any search/query/`GET` parameters from a URL that match the provided keys.

### Parameters

#### `base: URL | string`

The URL you’d like to remove some parameters from.

#### `keys: string[]`

An array of the keys you’d like to remove.

### Returns

A new URL created by remove the given parameters from the base URL.

### Examples

```typescript
import { removeParams } from '@revolutionarygamesco/common/testing'

removeParams('https://test.com/path?a=1&b=2', ['b']) // new URL('https://test.com/path?a=1')
removeParams('https://test.com/path?a=1&b=2', ['a', 'b']) // new URL('https://test.com/path')
```

### See also
- [addParams](./addParams)