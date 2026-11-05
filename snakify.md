**snakify** turns an array of strings into a single snake-case string.

### Parameters

#### `elements: string[]`

The strings to combine.

### Returns

A snake-case string made from the elements provided.

### Examples

```typescript
import { snakify } from '@revolutionarygamesco/common'

snakify(['snake', 'case', 'string'] // snake_case_string
```

### See also

* [camelize](./camelize)
* [kebabize](./kebabize)
* [snakifyCamel](./snakifyCamel)
* [snakifyKebab](./snakifyKebab)