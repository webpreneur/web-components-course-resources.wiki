## `document.createElement()`


## `new` operator

Instantiate your component via the new operator instead of the document.createElement.

```js

const config = {
    theme: 'dark',
};

customElements.define('my-component',
  class extends HTMLElement {
    constructor(config) {

        this.config = config;

        const template = document.createElement('template');
        template.innerHtml = `<p>Hello World</p>`;

        super()
            .attachShadow({mode: 'open'})
            .append(template.cloneNode(true));
    }
    connectedCallback() {
        console.log(this.config);
    }
});

const MyComponent = customElements.get('my-component');

const myComponentInstance = new MyComponent(config);

document.body.appendChild(myComponentInstance);

```

### Advantages

You can pass params via the class constructor.