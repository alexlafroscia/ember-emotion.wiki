# Helper: `cx`

This helper passes each of the positional parameters straight through to the [`cx`](https://emotion.sh/docs/cx) function.  This can be useful for composing multiple `emotion` and "regular" classes together

The `cx` helper should be used in cases where you want to apply multiple `emotion` and non-emotion classes to an element. `emotion` classes will be reduced to remove conflicting properties, and global classes are left alone. It's useful for avoiding the need to format a `concat` statement very specifically to join a bunch of classes together -- that is all handled by the library.

```hbs
<p class={{cx 'some-global-class' (emotion-class 'some-scoped-class')}}>
  This will have both the global and scoped classes applied
</p>
```