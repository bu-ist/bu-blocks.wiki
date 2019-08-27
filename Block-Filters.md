# Block Filters

Each block provided by this plugin has (at least) three filters that can be used to modify the block.

## JavaScript Filters

### Block Classnames

The filters for modifying the classname on the outermost element of the block follow the `buBlocks.blockName.classNames` naming convention. The argument passed to the callback is a string of the current class list.

Use of this filter would look like the following:
```js
/**
 * Add a class to the Aside block.
 * 
 * @param {string} classes Classnames currently applied to the block.
 */
function asideBlockClassName( classes ) {
	return `${classes} my-added-class`;
}

wp.hooks.addFilter(
	'buBlocks.aside.classNames',
	'my-plugin-or-theme/blockFiltering',
	function asideBlockClassName
);
```

### After Opening

The filters for adding markup or components just after the opening tag of the block's outermost element in the edit function and the save function respectively follow the `buBlocks.blockName.afterOpening` and `buBlocks.blockName.afterOpeningOutput` naming conventions. These are separate filters as the value returned by their callback functions may need to be different depending on the use case. For simple cases, the filters can both hook the same function.

Also note that the only argument passed by these filters is an empty string, which may need to be modified if the intended use is to add a component to the block.

A simple example of the use of this filter:
```js
/**
 * Add an h3 tag after the opening of the Aside block.
 */
function asideBlockAfterOpening() {
	return wp.element.createElement( 'h3', {}, 'My h3 content' );
}

wp.hooks.addFilter(
	'buBlocks.aside.afterOpening',
	'my-plugin-or-theme/blockFiltering',
	asideBlockAfterOpening
);
wp.hooks.addFilter(
	'buBlocks.aside.afterOpeningOutput',
	'my-plugin-or-theme/blockFiltering',
	asideBlockAfterOpening
);
```

### Before Closing

The filter for adding markup or components just before the closing tag of the block's outermost  element in the edit function and the save function respectively follow the `buBlocks.blockName.beforeClosing` and `buBlocks.blockName.beforeClosingOutput` naming conventions. Implementation of these filters is the same as the `afterOpening` and `beforeClosing` filters.

## PHP Filters

Blocks with server-side rendering also have PHP filters to match their JavaScript equivalents. They follow these naming conventions:
* `bu_blocks_blockname_classnames`
* `bu_blocks_blockname_after_opening`
* `bu_blocks_blockname_before_closing`

## List of Block Filters

### Aside

* `buBlocks.aside.classNames`
* `buBlocks.aside.afterOpening`
* `buBlocks.aside.beforeClosing`
* `buBlocks.aside.afterOpeningOutput`
* `buBlocks.aside.beforeClosingOutput`

### BUniverse

* `buBlocks.buniverse.classNames`
* `buBlocks.buniverse.afterOpening`
* `buBlocks.buniverse.beforeClosing`
* `buBlocks.buniverse.afterOpeningOutput`
* `buBlocks.buniverse.beforeClosingOutput`

### Button

* `buBlocks.button.classNames`
* `buBlocks.button.afterOpening`
* `buBlocks.button.beforeClosing`
* `buBlocks.button.afterOpeningOutput`
* `buBlocks.button.beforeClosingOutput`

### Click to Tweet

This is a format added to the Paragraph block, and as such, does not have any filters.

### Custom HTML

The nature of this block is such that it neither needs nor lends itself to the addition of filters.

### Drawer

* `buBlocks.drawer.classNames`
* `buBlocks.drawer.afterOpening`
* `buBlocks.drawer.beforeClosing`
* `buBlocks.drawer.afterOpeningOutput`
* `buBlocks.drawer.beforeClosingOutput`

### Headline

* `buBlocks.headline.classNames`

The headline block consists of a single `RichText` component, and therefore has no `beforeOpening` or `afterClosing` filters. 

### Intro Paragraph

* `buBlocks.introparagraph.classNames`
* `buBlocks.introparagraph.afterOpening`
* `buBlocks.introparagraph.beforeClosing`
* `buBlocks.introparagraph.afterOpeningOutput`
* `buBlocks.introparagraph.beforeClosingOutput`

### Leadin

* `buBlocks.leadin.classNames`
* `buBlocks.leadin.afterOpening`
* `buBlocks.leadin.beforeClosing`
* `buPrepress.PrimaryTerm`
  * General hook used BU-Prepress for outputting the primary term markup. Accepts:
    * `content` {string} Original content to filter (unused).
    * `props`   {object} The block properties.
    * `classes` {string} Additional classes to add to the primary term markup.
* `buBlocks.leadin.metaBar`
  * Used by BU-Prepress for outputting the metabar block. Accepts:
    * `content` {string}  Original content to filter (unused).
    * `metabar` {boolean} Whether to display the metabar. 
* `bu_blocks_leadin_classnames`
* `bu_blocks_leadin_after_opening`
* `bu_blocks_leadin_before_closing`
* `bu_blocks_leadin_primary_term` Action hook used by BU-Prepress for outputting the primary term markup
* `bu_blocks_leadin_meta_bar` Action hook used by BU-Prepress for outputting the metabar block
* `bu_blocks_publication_slug` General hook 
* `bu_blocks_background` - General action hook used by the Background component

### Listicle

* `buBlocks.listicle.classNames`
* `buBlocks.listicle.afterOpening`
* `buBlocks.listicle.beforeClosing`
* `buBlocks.listicle.afterOpeningOutput`
* `buBlocks.listicle.beforeClosingOutput`

### Modal

* `buBlocks.modal.classNames`
* `buBlocks.modal.afterOpening`
* `buBlocks.modal.beforeClosing`
* `buBlocks.modal.afterOpeningOutput`
* `buBlocks.modal.beforeClosingOutput`

### Photo Essay

* `buBlocks.photoessay.classNames`
* `buBlocks.photoessay.afterOpening`
* `buBlocks.photoessay.beforeClosing`
* `buBlocks.photoessay.afterOpeningOutput`
* `buBlocks.photoessay.beforeClosingOutput`

### Pull Quote

* `buBlocks.pullquote.classNames`
* `buBlocks.pullquote.afterOpening`
* `buBlocks.pullquote.beforeClosing`
* `buBlocks.pullquote.afterOpeningOutput`
* `buBlocks.pullquote.beforeClosingOutput`

### Related Stories

### Slideshow

### Stats

* `buBlocks.stats.classNames`
* `buBlocks.stats.afterOpening`
* `buBlocks.stats.beforeClosing`
* `buBlocks.stats.afterOpeningOutput`
* `buBlocks.stats.beforeClosingOutput`