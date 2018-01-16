If all you want is some style on the wrapping element, you can generate and set the class name directly in your `component.js` or `controller.js` file. This is functionally identical to having a `styles.js` with only a `default` export.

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
