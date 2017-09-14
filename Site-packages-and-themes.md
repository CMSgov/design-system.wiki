The design system supports the ability to "theme" certain aspects like its color palette, type scale, and spacing. This is accomplished by overriding the default Sass variables, as documented on [design.cms.gov](https://design.cms.gov). You can also [browse the source files](https://github.com/CMSgov/design-system/tree/master/packages/support) to identify all Sass variables used in the design system.

## Previewing and compiling themes

The design system's tooling supports the ability to preview your project's theme in the context of the design system's documentation site. This can be a convenient way to see how your project's Sass affects the existing component styles.

### Setting it up

In order for this all to work, your theme's files should be structured in a particular way. At a minimum, your theme directory should have a `src/index.scss` file, which is what will be used to override and augment the design system's styling. 

For example:

```
└── my-theme             // the root of your theme (can be named whatever)
    └── src
        └── index.scss
```

And an example `index.scss` might look like:

```sass
$color-primary: #ff0000;
```

### Previewing locally

First, clone the design system's repo onto your local machine if it's not already:

```
git clone https://github.com/CMSgov/design-system.git
``` 
