Documentation is automatically generated based on CSS and JS comments. In order for this to work, you need to follow some conventions defined by the tools we use to generate the documentation: [KSS](https://github.com/kss-node/kss-node) and [react-docgen](https://github.com/reactjs/react-docgen).

# KSS Documentation

KSS is the primary way you'll write documentation. We use KSS to parse Sass comment blocks to extract documentation, and it expects your comment block to follow this particular format:

```css
/*
[Heading]

[Description]

[@flags]

Markup:
[HTML or EJS snippet]

[Modifiers]

Style guide: [Reference]
*/
```

A real-world example of a KSS comment block is below:

```css
/*
Buttons

Use buttons to signal actions.

@react-component Button

Markup:
<button type="button" class="ds-c-button {{modifier}}">Button label</button>

.ds-c-button--primary - The primary call-to-action

Style guide: components.buttons
*/

.ds-c-button {
  ...
}

.ds-c-button--primary {
  ...
}

/*
KSS doesn't care about this comment since it doesn't have a Reference
*/
```

The example above would create a new documentation page with a URL path of `/components/buttons`.

For more info on writing KSS-compatible comments, [view the KSS Spec](https://github.com/kss-node/kss/blob/spec/SPEC.md) or view existing KSS comments within this repo.

### Markup

Markup examples can be written in plain HTML or [EJS](http://ejs.co/).

EJS example:

```
Markup:
<% ['bottom', 'left', 'right', 'top'].forEach(name => { -%>
  <div class="ds-u-margin-<%= name %>--1"></div>
<% }) -%>
```

### `@flags`

To extend the default functionality of KSS, we've implemented support for custom flags. Flags should always come after the description.

- **`@hide-markup`** Hides the markup's code snippet in the generated documentation page.
- **`@react-component [COMPONENT DISPLAY NAME]`** Indicates the component has a corresponding React component and example. Example: `@react-component Button`. See [File naming](#file-naming) below for more info.
- **`@status [VALUE]`** Selects the status badge to display on the documentation page. Example values: `prototype`, `alpha`, `beta`.
- **`@uswds [URL]`** Marks the component as a US Web Design Standard component. Enter the URL so the documentation can link to the corresponding USWDS page.

----

# React Documentation

Using [`react-docgen`](https://github.com/reactjs/react-docgen), we extract documentation from comments in React component files. The documentation can include an overall description and a description for each of the component's `propTypes`.

### Description

To document a description for your component, include it on a line above the class definition like so:

```js
/**
 * A Button component description
 */
export class Button extends React.PureComponent {
```

### `PropTypes`

If a React component expects any `props`, you should document them within the component's [`propTypes` property](https://facebook.github.io/react/docs/typechecking-with-proptypes.html). To include a description for a `prop`, include it as a comment above the key/value like so:

```js
Button.propTypes = {
  label: React.PropTypes.node.isRequired,
  /**
   * Overwrite the button's `class` attribute by providing your own 
   */
  className: React.PropTypes.string
};
```

# File naming

Name and structure components as follows in order for docs generation to work as expected. 

For a component named "Foo", you would have the following:

```
└── components
    └── Foo                     A directory holding all relevant component files
        ├── Foo.scss            Styling and KSS comment blocks
        ├── Foo.jsx             React component
        ├── Foo.test.jsx        React component tests
        └── Foo.example.jsx     React component used to render an example
```