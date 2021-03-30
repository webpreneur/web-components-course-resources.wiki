# CSS Selectors

## :host-context()

### Description

Select only instances of the custom element that are inside a particular ancestor.

### Examples

The following code will apply dark theming to all paragraph elements of the component if the web component is hosted inside of a body element of a CSS class of `dark-theme`.

```css
:host-context(body.dark-theme) p {
  background: black;
  color: white;
}
```

### References
* [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/:host-context())
* [caniuse]()

## :host


### References
* [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/:host)
* [caniuse]()

## :host()

The following code will apply text colors accordingly to the color attribute of the web component.

```css
:host([color="red"]) {
    color: red;
}
:host([color="blue"]) {
    color: blue;
}
```

```html
<my-component color="red">This text will be red.</my-component>
<my-component color="blue">This text will be blue</my-component>
```

According to the following code the `display` property of the `host` element of this component will be set to `grid`

```css
:host(.grid) {
    display: grid;
}
```
```html
<my-component class="grid"></my-component>
```

### References
* [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/:host())
* [caniuse]()

## ::part
You can specify a "styleable" part on any element in your shadow tree.

### References
* [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/::part)
* [Explainer: CSS Shadow ::part and ::theme](https://github.com/fergald/docs/blob/master/explainers/css-shadow-parts-1.md)

## ::theme

Only proposed?


## :defined
The `:defined` CSS pseudo-class represents any element that has been defined. This includes custom elements that have been successfully defined (i.e. with the `CustomElementRegistry.define()` method).

### Examples

#### Hiding elements until they are defined

This is useful if you have a complex custom element that takes a while (eg. due to a `fetch` request) to load into the page — you might want to hide instances of the element until definition is complete, so that you don't end up with flashes of ugly unstyled elements on the page.

```css
my-component:not(:defined) {
  display: none;
}

my-component:defined {
  display: block;
}
```

### References

* [MDN `:defined`](https://developer.mozilla.org/en-US/docs/Web/CSS/:defined)
* [CodePen | webpreneur - `CustomElements.whenDefined()` & `:defined`](https://codepen.io/webpreneur/pen/KKaNKRW)


## ::slotted
The `::slotted()` CSS pseudo-element represents any element that has been placed into a slot inside an HTML template.

### Examples

```css
/* Selects any element placed inside a slot */
::slotted(*) {
  font-weight: bold;
}

/* Selects any <span> placed inside a slot */
::slotted(span) {
  font-weight: bold;
}

```


### References

* [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/::slotted)

## Browser Support

| CSS selector    | Edge          | Firefox       | Chrome        | Safari          | Opera         |
|-----------------|---------------|---------------|---------------|-----------------|---------------|
| :host           | Jan 2020 (79) | Jan 2020 (72) | Mar 2019 (73) | Mar 2020 (13.1) | Apr 2019 (60) |
| :host-context() |               |               |               |                 |               |
| ::part          |               |               |               |                 |               |
| ::theme         |               |               |               |                 |               |