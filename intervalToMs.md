**intervalToMs** returns the number of milliseconds in an interval.

#### `interval: string`

An interval of time, written out using Arabic numerals and the descriptors `second`, `seconds`, `minute`, `minutes`, `hour`, `hours`, `day`, `days`, `week`, or `weeks`. It does _not_ include compound intervals (e.g., `2 weeks, 1 day, 3 hours, and 15 minutes`).

### Returns

The number of milliseconds in the interval, or `-1` if no interval could be identified.

### Examples

```typescript
import { intervalToMs } from '@revolutionarygamesco/common'

intervalToMs('1 second') // 1,000
intervalToMs('2 seconds') // 2,000
intervalToMs('10 seconds') // 10,000
intervalToMs('1 minute') // 60,000
intervalToMs('2 minutes') // 120,000
intervalToMs('10 minutes') // 600,000
intervalToMs('1 hour') // 3,600,000
intervalToMs('2 hours') // 7,200,000
intervalToMs('10 hours') // 36,000,000
intervalToMs('1 day') // 86,400,000
intervalToMs('2 days') // 172,800,000
intervalToMs('10 days') // 864,000,000
intervalToMs('1 week') // 604,800,000
intervalToMs('2 weeks') // 1,209,600,000
intervalToMs('10 weeks') // 6,048,000,000
```