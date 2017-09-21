The design system supports the ability to "theme" certain aspects like its color palette, type scale, and spacing. This is accomplished by overriding the default Sass variables, as documented on [design.cms.gov](https://design.cms.gov). You can also [browse the source files](https://github.com/CMSgov/design-system/tree/master/packages/support) to identify all Sass variables used in the design system.

## Previewing and compiling themes

The design system's tooling supports the ability to preview your project's theme in the context of the design system's documentation site. This can be a convenient way to preview how your project's Sass affects the existing component styles.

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

1. First, clone the design system's repo onto your local machine if it's not already:

   ```
   git clone https://github.com/CMSgov/design-system.git
   ``` 
1. Then, run through the [Installation instructions](https://github.com/CMSgov/design-system/blob/master/CONTRIBUTING.md#running-locally) and confirm you can run and generate the design system's documentation locally. 
1. Create a `themes` directory inside of the design system's `packages` directory:
   ```
   mkdir -p design-system/packages/themes
   ```
1. Then place or symlink your theme's directory into `packages/themes`. Here's an example of how to symlink your directory if you don't want to copy the files over:
   ```
   ln -s /absolute/path/to/my-theme/ design-system/packages/themes
   ```
   At this point, the design system directory should have a file structure like...
   ```
   └── design-system
       └── packages
           ├── core
           ├── themes
           │   └── my-theme                    // this can be named whatever
           └── other design system packages...
   ```   
1. From the root of the design system's directory, you can now run `yarn start:theme` to generate documentation and preview your theme's styles. If you'd like to use the design system's tooling to also compile your theme's files, you can run `yarn build:theme`.

### Generating documentation for your theme

Since your theme is now using the design system's tooling, this means you can also create new documentation pages from your theme's files using the same methods used for creating the design system's documentation! [Learn how to write documentation](https://github.com/CMSgov/design-system/wiki/writing-documentation).

Note: If you plan to document and show React component examples, your theme directory should include a valid [`.babelrc`](https://babeljs.io/docs/usage/babelrc/) to describe how your modules should be transformed.