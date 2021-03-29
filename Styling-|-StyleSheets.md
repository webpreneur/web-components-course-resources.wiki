# CSS StyleSheets

We can insert style rules via the `insertRule()` method of the `CSSStyleSheet API`. Which accepts `@import` rules too. Therefore we can insert style rules of seperate CSS files, so we can write our component styles in their own CSS file. We do not have to write them as template strings inside the component class.

## CSSStyleSheet.insertRule()
### Syntax
`stylesheet.insertRule(rule [, index])`

* `rule` - this could be a `rule-set` or an [at-rule](https://developer.mozilla.org/en-US/docs/Web/CSS/At-rule)
* `index` - a positive integer less than or equal to `stylesheet.cssRules.length`. **All `@import` at-rules must precede the style rules!**


### Restrictions
* If trying to insert an `@import` at-rule after a style rule, the method aborts with a `HierarchyRequestError`.

### Example

```js
class MyComponent extends HTMLElement {
  constructor() {
    super();
    this.attachShadow({ mode: "open" });
    const style = document.createElement("style");
    style.innerText = `:host { font-family: 'Raleway', sans-serif; }`;
    this.shadowRoot.appendChild(style);
  }
  connectedCallback() {
    const styleSheet = this.shadowRoot.styleSheets[0];
    styleSheet.insertRule(`@import url('https://fonts.googleapis.com/css2?family=Raleway&display=swap')`);
  }
}
```
## ShadowRoot.styleSheets

The `styleSheets` `read-only` property of the `ShadowRoot` interface returns a `StyleSheetList` of `CSSStyleSheet` objects, for stylesheets explicitly linked into or embedded in a shadow tree.

## Important to note

The `CSSStyleSheet constructor`, `replace()` and `replaceSync()` methods are not yet implemented in Firefox and Safari!

## References

* [MDN CSSStyleSheet](https://developer.mozilla.org/en-US/docs/Web/API/CSSStyleSheet)
* [Can I use - CSSStyleSheet() constructor](https://caniuse.com/mdn-api_cssstylesheet_cssstylesheet)
* [Can I use - CSSStyleSheet() replace](https://caniuse.com/mdn-api_cssstylesheet_replace)
* [Can I use - CSSStyleSheet() replaceSync](https://caniuse.com/mdn-api_cssstylesheet_replacesync)
* [MDN - ShadowRoot.styleSheets](https://developer.mozilla.org/en-US/docs/Web/API/ShadowRoot/styleSheets)
* [Chrome Web Dev - Constructable Stylesheets: seamless reusable styles](https://developers.google.com/web/updates/2019/02/constructable-stylesheets)