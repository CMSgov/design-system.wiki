Documentation is automatically generated based on CSS and JS comments. In order for this to work, you need to follow some conventions defined by the tools we use to generate the documentation: [KSS](https://github.com/kss-node/kss-node) and [react-docgen](https://github.com/reactjs/react-docgen).

# KSS Documentation

KSS is the primary way you'll write documentation. We use KSS to parse Sass comment blocks to extract documentation, and it expects your comment block to follow this particular format:

```css
/*
[Heading]

[Description]

[@flags]

Markup:
[HTML snippet]

[Modifiers]

Style guide: [Reference URI]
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
KSS doesn't care about this comment since it
doesn't have a Reference URI
*/
```

For more info on writing KSS-compatible comments, [view the KSS Spec](https://github.com/kss-node/kss/blob/spec/SPEC.md) or view existing KSS comments within this repo.

### `@flags`

To extend the default functionality of KSS, we've implemented support for custom flags. Flags should always follow the description, or the title if there's no description

The format for a flag is `@[flag-name]` `[value]`.

**`@react-component` [Component path]**

This flag will include documentation extracted from the specified React component. The component path should be relative to the `src/scripts` directory.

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

If applicable, you should always assign the [`propTypes` property])https://facebook.github.io/react/docs/typechecking-with-proptypes.html) to a component and specify its validators. Documentation will be auto-generated based on these `propTypes`. To include a description for a `prop`, include it as a comment above the key/value like so:

```js
Button.propTypes = {
  label: React.PropTypes.string.isRequired,
  /**
   * Overwrite the button's class attribute by providing your own 
   */
  className: React.PropTypes.string
};
```