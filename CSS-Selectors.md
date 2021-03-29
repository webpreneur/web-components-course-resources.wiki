## :host-context()

The following code will apply dark theming to the paragraph element of the component if the web component is hosted inside of a body element of a CSS class of `dark-theme`.

```css
:host-context(body.dark-theme) p {
  background: black;
  color: white;
}
```