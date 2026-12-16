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

* [Alphanumeric characters](./Alphanumeric-characters)
* [Time](./Time)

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
* [escapeJSONPointer](./escapeJSONPointer)
* [interpolate](./interpolate)
* [makeOxfordList](./makeOxfordList)
* [splitCamel](./splitCamel)
* [splitKebab](./splitKebab)
* [splitSnake](./splitSnake)
* [camelize](./camelize)
* [camelizeKebab](./camelizeKebab)
* [camelizeSnake](./camelizeSnake)
* [kebabize](h./kebabize)
* [kebabizeCamel](./kebabizeCamel)
* [kebabizeSnake](./kebabizeSnake)
* [snakify](./snakify)
* [snakifyCamel](./snakifyCamel)
* [snakifyKebab](./snakifyKebab)
* [unescapeJSONPointer](./unescapeJSONPointer)

### Time
* [intervalToMs](./intervalToMs)

### URLs
- [addParams](./addParams)
- [removeParams](./removeParams)

### Testing methods

* [getObjectRecord](./getObjectRecord)
* [getPrimitivesExcept](./getPrimitivesExcept)
* [loadYaml](./loadYaml)

### Other methods

* [isWithinBounds](./isWithinBounds)
* [dedupe](./dedupe)
* [getObjectRecord](./getObjectRecord)
* [getNestedValue](./getNestedValue)
* [isUUID](./isUUID)
* [loadYaml](./loadYaml)
* [makeEnum](./makeEnum)
* [retryUntil](./retryUntil)
* [trimmedSplit](./trimmedSplit)