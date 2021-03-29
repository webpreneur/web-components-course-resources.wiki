# CSS StyleSheets

We can insert style rules via the `insertRule()` method of the `CSSStyleSheet API`. Which accepts `@import` rules too. Therefore we can insert style rules of seperate CSS files, so we can write our component styles in their own CSS file. (We do not have to write them as template strings inside the component class.

## Important to note

The `CSSStyleSheet constructor`, `replace()` and `replaceSync()` methods are not yet implemented in Firefox!