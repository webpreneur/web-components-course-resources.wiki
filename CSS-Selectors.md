## :host-context()

The following code will apply dark theming to all paragraph elements of the component if the web component is hosted inside of a body element of a CSS class of `dark-theme`.

```css
:host-context(body.dark-theme) p {
  background: black;
  color: white;
}
```