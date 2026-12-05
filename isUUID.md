**isUUID** tells you if its argument is a valid UUID or not.

### Parameters

#### `candidate: unknown`

The value you want to test.

### Returns

`true` if `candidate` is a string that conforms to the pattern of a UUID, or `false` if it does not.

### Examples

```typescript
import { isUUID } from '@revolutionarygamesco/common'

isUUID(crypto.randomUUID()) // true
isUUID('hello i am a uuid') // false
isUUID(42) // false
isUUID({ title: 'Grandma\'s Potato Salad Recipe' }) // false
```