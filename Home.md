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

## Constants

* [Alphanumeric Characters](./alphanumeric)
* [HTTP Status Codes](./http-status-codes)

## Methods

### Type guards

* [isBoolean](./isBoolean)
* [isOptionalBoolean](./isOptionalBoolean)
* [isBooleanArray](./isBooleanArray)
* [isDate](./isDate)
* [isOptionalDate](./isOptionalDate)
* [isDateArray](./isDateArray)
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
* [makeOptionalGuard](./makeOptionalGuard)
* [makeObjectGuard](./makeObjectGuard)
* [makePartialGuard](./makePartialGuard)
* [makeStringUnionGuard](./makeStringUnionGuard)
* [makeTupleGuard](./makeTupleGuard)

### Object property inspection methods

* [getAllPartials](./getAllPartials)
* [hasAll](./hasAll)
* [hasOnly](./hasOnly)
* [hasExactly](./hasExactly)

### Number methods

* [clamp](./clamp)
* [degreesToRadians](./degreesToRadians)
* [radiansToDegrees](./radiansToDegrees)
* [isWithinRange](./isWithinRange)
* [parseFloatOr](./parseFloatOr)
* [parseIntOr](./parseIntOr)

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
* [getNestedValue](./getNestedValue)
* [makeEnum](./makeEnum)
* [retryUntil](https://github.com/revolutionarygamesco/common/wiki/retryUntil)
* [stockArray](./stockArray)