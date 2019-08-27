# Block Filters

Each block provided by this plugin has (at least) three filters that can be used to modify the block.

## Block Classnames

The filter for modifying the classname on the outermost element of the block follow the `buBlocks.blockName.classNames` naming convention. The argument passed to the callback is a string of the current class list.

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

## After Opening

The filter for adding markup or components just after the opening tag of the block's outermost element follow the `buBlocks.blockName.afterOpening` naming convention.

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
```

## Before Closing

The filter for adding markup or components just before the closing tag of the block's outermost element follow the `buBlocks.blockName.beforeClosing` naming convention. Implementation of this filter is the same as the `afterOpening` filter.