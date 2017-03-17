# 🚨 WORK IN PROGRESS

We use several tools to help generate the documentation. Things are a little funky, so this document is meant to help shine some light on what's actually going on, with the goal of helping think through potential areas of improvement/simplification.

## The anatomy of a page

At a high level, each documentation page is a JSON object which is rendered by React. The JSON object's shape is that of a [KssSection](http://kss-node.github.io/kss-node/api/master/module-kss.KssSection.html) (with slight modifications): 

- `depth` (**required**): Indicates how many levels a page is nested. If its `depth` is `0`, then it's a top-level page. The site currently limits the amount of nesting to 2 levels. Any section with a `depth` value of `2` or greater is rendered in the body of its parent. The reason for this is that, by default, each [KSS comment block](/CMSgov/design-system/wiki/writing-documentation#kss-documentation) would get rendered as its own page. This is pretty limiting, and so by limiting the nesting depth, we're able to render multiple KSS comment blocks on the same page, giving us more flexibility with how content is displayed.
- `description`: The section's content formatted as HTML.
- `header` (**required**): The section's title

markup: String,
modifiers: Array,
parentReference: String,
reference: String,
referenceURI: String (required),
sections: Array,
source: Object,
weight: Number