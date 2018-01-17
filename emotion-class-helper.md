# Helper: `emotion-class`

The `emotion-class` helper looks up an export from the adjacent `styles.js` file and returns the `emotion` class name.

```javascript
// components/foo-bar/styles.js
import { css } from 'emotion';

export const redText = css`
  color: red;
`;
```

```hbs
{{! components/foo-bar/template.hbs }}
<p class={{emotion-class 'redText'}}>
  This text is red
</p>
```