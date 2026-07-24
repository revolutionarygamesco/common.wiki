**selectRandomVariation** returns one randomly-chosen variation from a string of slash-separated options.

### Parameters

#### `variations: string`

A string of slash-separated options to randomly choose from.

### Returns

One of the options, chosen randomly.

### Examples

```typescript
import { selectRandomVariation } from '@revolutionarygamesco/common'

selectRandomVariation('to-MAY-to / to-MAH-to') // Either 'to-MAY-to' or 'to-MAH-to'
```