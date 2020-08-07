Amino's theme is defined in CSS at the base level, but that doesn't provide much in the way of type-correctness. To help get around this, `amino-ui/core` has a strongly typed `AminoTheme` object that you can import and use to gain access to type introspection and autocomplete, rather than using just plain CSS variables.

## Usage example

```tsx
import { AminoTheme } from '@amino-ui/core'

...

const StyledExampleComponent = styled.div`
  color: var(${AminoTheme.primary});
`
```