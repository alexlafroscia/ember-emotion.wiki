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

## Dynamically computing a CSS class on the wrapping element

If you want to generate some CSS based on the state of the component, you can create a computed property that returns the `emotion` class name and use that with `classNameBindings`.

```javascript
import Component from '@ember/component';
import { computed } from '@ember/object';
import { css } from 'emotion';

export default Component.extend({
  classNamesBindings: ['emotionClass'],

  hasError: false,

  emotionClass: computed('hasError', function() {
    const hasError = this.get('hasError');

    return css`
      color: ${hasError ? 'red' : 'black'}
    `;
  })
});
```

## Using computed classes in the template

You can always create a computed property that returns an `emotion` class and and use that directly in your template as well. This allows you to achieve something similar to `react-emotion`, where the component state can drive the style.

```javascript
import Component from '@ember/component';
import { computed } from '@ember/object';
import { css } from 'emotion';

export default Component.extend({
  hasError: false,

  emotionClass: computed('hasError', function() {
    const hasError = this.get('hasError');

    return css`
      color: ${hasError ? 'red' : 'black'}
    `;
  })
});
```

```hbs
<p class={{emotionClass}}>
  This text might be red or black
</p>
```