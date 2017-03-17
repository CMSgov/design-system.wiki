# 🚨 WORK IN PROGRESS

We use several tools to help generate the documentation. Things are a little funky, so this document is meant to help shine some light on what's actually going on, with the goal of helping think through potential areas of improvement/simplification.

## The anatomy of a page

At a high level, each documentation page is a JSON object which is rendered by React. The JSON object's shape is that of a [KssSection](http://kss-node.github.io/kss-node/api/master/module-kss.KssSection.html), with slight modifications: 

#### `depth` - Number - Required

Indicates how many levels a page is nested. If its `depth` is `0`, then it's a top-level page. Section is a depth of 3 or more, it'

description: String,
header: String,
markup: String,
modifiers: Array,
parentReference: String,
reference: String,
referenceURI: String (required),
sections: Array,
source: Object,
weight: Number