## React

- Always use JSX syntax (don't use `React.createElement`)
- Use PascalCase for React component names, e.g. `ChoiceList`
- Use the `.jsx` extension and component name for filenames. E.g., `ChoiceList.jsx`
- When possible, use [stateless functional components](https://facebook.github.io/react/docs/components-and-props.html#functional-and-class-components). When that's not possible, extend [`React.PureComponent`](https://facebook.github.io/react/docs/react-api.html#react.purecomponent). When that's not possible, then extend [`React.Component`](https://facebook.github.io/react/docs/r eact-api.html#react.component)
- Build components that are safe to render server-side. This means components must be pure functions of their `props` and `state`, and you only have access to a subset of lifecycle methods: 
  - `getInitialState()`
  - `getDefaultProps()`
  - `componentWillMount()`
  - `render()`