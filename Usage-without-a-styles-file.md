# Usage without `styles.js`

You can use `emotion` directly from a `Component` or `Controller` by importing the module from there.  There are a few instances you might do this:

## Applying a class to the wrapping element

If all you want is some style on the wrapping element, you can generate and set the class name directly

```javascript
import Component from '@ember/component';
import { css } from 'emotion';

const redTextClass = css`
  color: red;
`;

export default Component.extend({
  classNames: [redTextClass]
});
```
