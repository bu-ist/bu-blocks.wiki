# Background

The Background component renders an interface for adding background media via upload, URL, or the Media Library, and optionally, controlling its opacity.

## Usage

```jsx
import Background, { BackgroundAttributes } from '../../components/background';

registerBlockType( 'prefix/blockname', {
	title: __( 'Block Name' ),
	attributes: {
		...BackgroundAttributes,
	},

<Background
	blockProps={ props }
/>
```

### onChange

Additional handling when media is selected.

- Type: `Function`
- Required: No

The argument passed to the callback is the object returned by the selected media item.

## Props

The component accepts the following props.

### allowedMediaTypes

The media types to allow to be added as background media.

- Type: `Array`
- Required: No
- Default: `[ 'image', 'video' ]`

### blockProps

The `props` object of the block using the component.

- Type: `Object`
- Required: Yes

### className

The className to apply to the media element.

- Type: `String`
- Required: No
- Default: `bu-blocks-background`

### imageSize

Specify a registered image size to use if allowing an image as the background media type.

- Type: `String`
- Required: No
- Default: `full`

### inlinePlaceholder

Opt-in property to display the media upload/add control in the main content area.

- Type: `Boolean`
- Required: No
- Default: `false`

### options

The option controls to display. As of now, there is only one - `opacity`.

Set as an empty array to display no options.

- Type: `Array`
- Required: No
- Default: `[ 'opacity' ]`

### placeholderText

The title to display for the media upload/add control.

- Type: `String`
- Required: No
- Default: `"Add Media"`