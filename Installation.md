# Installation

Using `ember-emotion` in your application is easy; start by installing the addon like you normally would

```bash
ember install ember-emotion
```

This will add the new dependency to your application, as well as run the default generator, which overrides the default `resolver.js` file in your app to include the required mixin.

If you have a custom `resolver.js` already, or for some reason the blueprint does not work correctly, you can easily import the resolver extension yourself.

```javascript
// app/resolver.js
import Resolver from 'ember-resolver';
import ResolveStyles from 'ember-emotion/mixins/resolver';

export default Resolver.extend(ResolveStyles);
```

# Overwriting the `emotion` version

If you want a different version of `emotion` than the one that's defined by an addon, you can add `emotion` as a direct dependency of your app

```bash
yarn add emotion
```

Your version should override the version defined by the addon, importing yours instead.