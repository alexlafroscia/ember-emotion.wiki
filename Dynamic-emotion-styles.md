# Dynamic emotion styles

With Ember's binding system, you can create an experience similar to `react-emotion`, where the state of the component drives the styles directly.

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

You can always create a computed property that returns an `emotion` class and and use that directly in your template as well.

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