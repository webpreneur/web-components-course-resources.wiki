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

### References
* [MDN - Using templates and slots](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_templates_and_slots)
* [MDN - `<slot>` element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/slot)
* [MDN - `<template>` element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/template)
* [MDN - `HTMLTemplateElement`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLTemplateElement)


## HTML `<slot>` element
The HTML `<slot>` element is a placeholder inside a web component that you can fill with your own markup, which lets you create separate DOM trees and present them together.

### `name` property (attribute)
**Slots are identified by their name attribute.** A named slot is a `<slot>` element with a name attribute. This could be used to target specific slots inside of the web compononet from the outside.

#### Examples

In the following example our component template contains two slots with the names of `title` and `description`. When `<my-component>` is used in the document, **the slots are populated by slottable elements by including them inside the element with slot attributes** with the value of `description` and `title`. If the slot's content isn't defined when the element is included in the markup, the `title` slot just contains the fallback content `<h1>Cool (default) Title</h1>`.

```html
<my-component>
    <p slot="description">Description of the much cooler title</p>
    <h1 slot="title">This is a much cooler title</h1>
</my-component>

<template id="myComponentTemplate">
    <slot name="title">
        <h1>Cool (default) Title</h1>
    <slot>
    <slot name="description"></slot>
</template>
```


### `slotchange` event
The `slotchange` event is fired on an `HTMLSlotElement` instance (`<slot>` element) when the node(s) contained in that slot change.
⚠️ Note: the slotchange event doesn't fire if the children of a slotted node change — only if you change (e.g. add or delete) the actual nodes themselves.

### `assignedElements()` and `assignedNodes()` methods
The methods are returning a sequence of the elements/nodes assigned to this slot.


### References
* [MDN - slot](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/slot)
* [MDN - HTMLSlotElement.name](https://developer.mozilla.org/en-US/docs/Web/API/HTMLSlotElement/name)
* [MDN - Element.slot](https://developer.mozilla.org/en-US/docs/Web/API/Element/slot)
* [MDN - HTMLSlotElement: slotchange event](https://developer.mozilla.org/en-US/docs/Web/API/HTMLSlotElement/slotchange_event)
* [MDN - slotchange example](https://github.com/mdn/web-components-examples/tree/master/slotchange)
* [MDN - HTMLSlotElement.assignedElements()](https://developer.mozilla.org/en-US/docs/Web/API/HTMLSlotElement/assignedElements)
* [MDN - HTMLSlotElement.assignedNodes()](https://developer.mozilla.org/en-US/docs/Web/API/HTMLSlotElement/assignedNodes)