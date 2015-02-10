# How can I disable automatic validations?

The most frequent request is how does one disable a model from automatically validating?

**Don't.**

*Why?*

The concern with the automatic validations are usually around the *displaying* of the errors not necessarily the *running* of the errors. `ember-validations` is correct to automatically run the validations on `init`.

View-layer libraries like `ember-easy-form` will properly defer the *displaying* of errors until after a given input is interacted with or the form submission is attempted. However you are displaying your errors you should consider a similar approach:

```handlebars
{{#if displayErrors}}
  {{model.errors.firstName}}
{{/if}}
```