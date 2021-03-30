# Templates and Slots


## `<template>`: The Content Template element
The parser does process the contents of the `<template>` element while loading the page.

### `HTMLTemplateElement` `content`

The `content` contains the DOM subtree representing the `<template>` element's template contents.
⚠️ Directly using the value of the content could lead to unexpected behavior.
A DocumentFragment is not a valid target for various events, as such it is **often preferable to clone or refer to the elements within it**.

#### Examples

```js
const template = document.createElement('template');
const clone = template.content.cloneNode(true);
```


## References
* [MDN - Using templates and slots](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_templates_and_slots)
* [MDN - `<slot>` element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/slot)
* [MDN - `<template>` element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/template)
* [MDN - `HTMLTemplateElement`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLTemplateElement)