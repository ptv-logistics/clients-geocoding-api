
# CaptionsType

Enumeration to specify how the suggestion captions (caption and subCaption) are composed.  * `ADDRESS_ONLY` - The captions contain only searchable address content, so concatenating caption and subCaption yields a valid search text.  * `WITH_REPRESENTATIVE_POSTAL_CODE` - For suggestions where no single postal code applies (e.g. localities), the subCaption additionally hints a representative postal code that is not part of the search text.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { CaptionsType } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies CaptionsType

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CaptionsType
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


