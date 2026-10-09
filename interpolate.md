**interpolate** allows you to interpolate values into a string from a dictionary.

### Parameters

#### `str: string`

The string you’d like to interpolate values into. Mark values for interpolation by wrapping them in curly braces (e.g., `{name}`). These can be dot-separated paths (e.g., `{occupation.title}`).

### `dict: Record<string, unknown>`

The dictionary of values to look up for interpolation. The values are `unknown` so you can nest other dictionaries, but if the value you specify can’t be found or isn’t a string, that occurrence will be replaced with the path (e.g., `Hello, {path.not.found}!` will become `Hello, path.not.found!`).

### Returns

The interpolated string.

### Examples

```typescript
import { interpolate } from '@revolutionarygamesco/common'

const dict = { name: 'Jane Doe', person: 'woman', occupation: 'doctor' }

interpolate('{name} is a lovely {person}.', dict) // Jane Doe is a lovely woman.
interpolate('{name} is an excellent {occupation}.', dict) // Jane Doe is an excellent doctor.
interpolate('{name} has slain {foes.names}.', dict) // Jane Doe has slain foes.names.
```