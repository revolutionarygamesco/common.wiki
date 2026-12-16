**addParams** adds new search/query/`GET` parameters to a URL, returning the new URL.

### Parameters

#### `base: URL | string`

The URL you’d like to add some parameters to.

#### `params: URLSearchParams | string`

The search/query/`GET` parameters you’d like to add to the URL.

### Returns

A new URL created by adding the new parameters to the base URL.

### Examples

```typescript
import { addParams } from '@revolutionarygamesco/common/testing'

addParams('https://test.com/path?a=1', 'b=2') // new URL('https://test.com/path?a=1&b=2')
addParams(new URL('https://test.com/path?a=1'), 'b=2') // new URL('https://test.com/path?a=1&b=2')
addParams('https://test.com/path?a=1', new URLSearchParams('b=2')) // new URL('https://test.com/path?a=1&b=2')
addParams(new URL('https://test.com/path?a=1'), new URLSearchParams('b=2')) // new URL('https://test.com/path?a=1&b=2')
addParams('https://test.com/path', 'a=1') // new URL('https://test.com/path?a=1')
```

### See also
- [removeParams](./removeParams)