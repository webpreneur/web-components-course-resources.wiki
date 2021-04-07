# Web Component Writing Best Practices

## Naming Conventions

### Use Prefix

Use a component prefix when naming your components inside your library. 
For this Advanced Web Components course we are going to be using awc as our component name prefix such as `awc-modal`.

### Make properties lazy

A developer might attempt to set a property on your element before its definition has been loaded. 

[Further explanation at Web Fundamentals](https://developers.google.com/web/fundamentals/web-components/best-practices#lazy-properties)

```js
class MyComponent extend HTMLElement {
    connectedCallback() {
        [
            'selected',
            'loop',
            'navigation',
            'pagination',
            'disableDrag',
            'slidesPerView',
            'reducedMotion',
            'autoFocus',
        ].forEach(prop => this._upgradeProperty(prop));
    }
    /**
    * Used for upgrading properties in case this element is upgraded lazily.
    * @param {*} prop
    * @private
    */
    _upgradeProperty(prop) {
        if (this.hasOwnProperty(prop)) {
            const value = this[prop];
            delete this[prop];
            this[prop] = value;
        }
    }
}
```

In the `connectedCallback()` we iterate over all of the observed attributes of the web component and pass their keys to the `_upgradeProperty method()`.
`_upgradeProperty()` captures the value from the unupgraded instance and deletes the property so it does not shadow the custom element's own property setter. This way, when the element's definition does finally load, it can immediately reflect the correct state.

### ``

```js
/**
    * Called whenever an observedAttribute's value changes.
    * @param {string} name The attribute's local name.
    * @param {*} oldValue The attribute's previous value.
    * @param {*} newValue The attribute's new value.
    * @fires MacroCarousel#macro-carousel-selected-changed
    * @private
*/
attributeChangedCallback(name, oldValue, newValue) {

}
```

### `connectedCallback()`

`connectedCallback()` fires when the element is inserted into the DOM.
It's a good place to set the initial `role`, `tabindex`, internal state, and install event listeners.

### `disconnectedCallback()`

Fires when the element is removed from the DOM. It's a good place to do clean up work like releasing references and removing event listeners.

### `static get observedAttributes()`

```js
/**
* An array of the observed attributes.
* @static
*/
return [
    'selected',
    'loop',
    'navigation',
];
```

### `getShadowElementByDataRef()` and REFS enum

Define the ...

```js
export const REFS = {
    FOO.TITLE: 'title',
    FOO.SUBTITLE: 'subtitle',
    BAZ.TITLE: 'title',
    BAZ.SUBTITLE: 'subtitle',
    BAZ.HERO_DESCRIPTION: 'hero-description',
}
```


```html
<template id="fooComponentTemplate">
    <h1 data-ref="title"></h1>
    <h2 data-ref="subtitle"></h2>
</template>

<template id="bazComponentTemplate">
    <h1 data-ref="title"></h1>
    <h2 data-ref="subtitle"></h2>
    <p data-ref="hero-description"></p>
</template>

```

```js
class BaseComponent extends HTMLElement {
    getShadowElementByDataRef(ref) {
        return this.shadowRoot.querySelector(`[data-ref="${ref}"]`);
    }
}

```

### `elements` property on the custom element constructor

```js

    connectedCallback() {
        this.elements = {
            title: this.shadowRoot.querySelector(FOO.TITLE),
            subtitle: this.shadowRoot.querySelector(FOO.SUBTITLE),
        }
    }

```


### jsdoc annotations



