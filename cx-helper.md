# Helper: `cx`

This helper passes each of the positional parameters straight through to the [`cx`](https://emotion.sh/docs/cx) function.  This can be useful for composing multiple `emotion` and "regular" classes together

```hbs
<p class={{cx 'some-global-class' (emotion-class 'some-scoped-class')}}>
  This will have both the global and scoped classes applied, without you needing to manually format a `concat` helper correctly to apply each of them
</p>
```