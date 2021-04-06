## Registering event listeners and handler callbacks

```html
  <a id="dec">-</a>
  <a id="inc">+</a>`;
```

```js
    this.shadowRoot.getElementById("inc").onclick = () => this.inc();
    this.shadowRoot.getElementById("dec").onclick = () => this.dec();
```

Here we are setting the [onclick](https://developer.mozilla.org/en-US/docs/Web/API/GlobalEventHandlers/onclick) property of the Element inside of the shadowRoot.