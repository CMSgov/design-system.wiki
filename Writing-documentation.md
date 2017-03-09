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

@react-component components/Button.jsx

Markup:
<button type="button" class="hc-c-button {{modifier}}">Button label</button>

.hc-c-button--primary - The primary call-to-action

Style guide: components.buttons
*/

.hc-c-button {
  ...
}

.hc-c-button--primary {
  ...
}

/*
KSS doesn't care about this comment since it doesn't have a Reference
*/
```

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
- **`@react-component`** Indicates the component has a corresponding React component and example. 
- **`@status [VALUE]`** Defines sevelopment status (ie. `Prototype`, `Alpha`, `Beta`)
- **`@uswds [URL]`** Marks the component as a US Web Design Standard component. Enter the URL so the documentation can link to the corresponding USWDS page.

# React Documentation

Using `react-docgen`, we extract documentation from comments in your React JSX files. The documentation includes a description and info on the component's props.

### Description

To document a description for your component, include it on a line above the class definition like so:

```js
/**
 * A Button component description
 */
class Button extends React.Component {
```

### Props

If applicable, you should always assign the [`propTypes` property](https://facebook.github.io/react/docs/typechecking-with-proptypes.html) to a component and specify its validators. Documentation will be auto-generated based on these `propTypes`. To include a description for a `prop`, include it as a comment above the key/value like so:

```js
Button.propTypes = {
  label: React.PropTypes.string.isRequired,
  /**
   * Overwrite the button's class attribute by providing your own 
   */
  className: React.PropTypes.string
};
```

# File naming and structure

Name and structure components as follows in order for docs generation to work as expected. 

For a component named "Foo", you would have the following:

```
└── components
    └── Foo                     A directory holding all relevant files
        ├── Foo.scss            Styling and KSS comments
        ├── Foo.jsx             React component and react-docgen comments
        ├── Foo.test.jsx        React component tests
        └── Foo.example.jsx     Example component render function for docs
```