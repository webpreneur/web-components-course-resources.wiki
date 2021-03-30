# `CustomElementRegistry`

The `CustomElementRegistry` interface provides methods for registering custom elements and querying registered elements. To get an instance of it, use the window.customElements property.

## `Window.customElements`

The customElements read-only property of the Window interface returns a reference to the `CustomElementRegistry` object, which can be used to register new custom elements and get information about previously registered custom elements.

## Methods

### `define()`
Defines a new custom element.

#### Autonomous custom element
Standalone elements; they don't inherit from built-in HTML elements. Note: Constructors for autonomous custom elements must extend HTMLElement.

#### Customized built-in element
These elements inherit from — and extend — built-in HTML elements.

```js
class WordCount extends HTMLParagraphElement {
  constructor() {
    super();

    const shadow = this.attachShadow({mode: 'open'});
    const text = document.createElement('span');
    text.textContent = 'Hello World';

    shadow.appendChild(text);

  }
}



// Define the new element
customElements.define('word-count', WordCount, { extends: 'p' });
```

### `get()`
Returns the constructor for a previously-defined custom element.

### `upgrade()`
Upgrades all shadow-containing custom elements in a Node subtree, even before they are connected to the main document.

#### Example

```js
const el = document.createElement("spider-man");


class SpiderMan extends HTMLElement {}
customElements.define("spider-man", SpiderMan);

console.assert(!(el instanceof SpiderMan)); // not yet upgraded

customElements.upgrade(el);
console.assert(el instanceof SpiderMan);    // upgraded!

```

### `whenDefined()`


## References
* [MDN - `CustomElementRegistry`](https://developer.mozilla.org/en-US/docs/Web/API/CustomElementRegistry)
* [MDN - `Window.customElements`](https://developer.mozilla.org/en-US/docs/Web/API/Window/customElements)