## Getting Started

To install the Revolutionary Games Common Library in your project, run:

```console
npm install @revolutionarygamesco/common --save
```

You can then add methods from the library and call them like this:

```typescript
import { isString } from '@revolutionarygamesco/common'

const x = 'Hello, world!'
if (isString(x)) console.log(x)
```

## Methods

### Type guards

* [isBoolean](./isBoolean)
* [isOptionalBoolean](./isOptionalBoolean)
* [isBooleanArray](./isBooleanArray)
* [isNumber](./isNumber)
* [isOptionalNumber](./isOptionalNumber)
* [isNumberArray](./isNumberArray)
* [isString](./isString)
* [isOptionalString](./isOptionalString)
* [isStringArray](./isStringArray)
* [isObject](./isObject)
* [isOptionalObject](./isOptionalObject)
* [makeArrayGuard](./makeArrayGuard)
* [makeRecordGuard](./makeRecordGuard)
* [makeStringUnionGuard](./makeStringUnionGuard)
* [makeTupleGuard](./makeTupleGuard)

### Number methods

* [clamp](./clamp)
* [degreesToRadians](./degreesToRadians)
* [radiansToDegrees](./radiansToDegrees)
* [isWithinRange](./isWithinRange)

### Randomizers

* [chance](./chance)
* [selectRandomBetween](./selectRandomBetween)
* [selectRandomElement](./selectRandomElement)
* [selectRandomBand](./selectRandomBand)
* [selectRandomVariation](./selectRandomVariation)
* [shuffleArray](./shuffleArray)

### String methods

* [capitalize](./capitalize)
* [decapitalize](./decapitalize)
* [makeOxfordList](./makeOxfordList)

### Testing methods

* [getObjectRecord](./getObjectRecord)
* [getPrimitivesExcept](./getPrimitivesExcept)
* [loadYaml](./loadYaml)

### Other methods

* [isWithinBounds](./isWithinBounds)
* [dedupe](./dedupe)
* [makeEnum](./makeEnum)
* [retryUntil](https://github.com/revolutionarygamesco/common/wiki/retryUntil)
* [stockArray](./stockArray)