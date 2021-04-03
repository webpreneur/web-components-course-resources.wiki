# Web Component Writing Best Practices

## Naming Conventions

### Use Prefix

Use a component prefix when naming your components inside your library. 
For this Advanced Web Components course we are going to be using awc as our component name prefix such as `awc-modal`.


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



### jsdoc annotations



