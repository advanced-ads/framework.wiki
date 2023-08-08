This class is designed to facilitate the rendering of form fields in a modular and extensible manner. It allows developers to dynamically add, remove, and render different types of form fields by associating field types. This helps maintain a clean and organised structure when dealing with form rendering tasks.

Usage:
The Form class can be used to create and manage forms in various contexts, such as plugin settings pages or custom admin interfaces. By utilizing this class, developers can centralize the management and rendering of form fields, making it easier to maintain and extend over time.

Example:
Here's an example of how the Form class might be used to create and render a form with different field types:

```php
use AdvancedAds\Framework\Form\Form;

// Create a new Form instance.
$form = new Form();

// Add fields to the form.
$form->add_field(
	[
		'id'      => 'placement-page-peel-layout',
		'type'    => 'radio',
		'name'    => $option_name . '[layout]',
		'label'   => __( 'Layout', 'advanced-ads-page-peel' ),
		'desc'    => __( 'How should the ad show up after it opened?', 'advanced-ads-page-peel' ),
		'value'   => isset( $options['layout'] ) ? $options['layout'] : 'triangle',
		'options' => [
			'triangle'  => __( 'Triangle', 'advanced-ads-page-peel' ),
			'rectangle' => __( 'Rectangle', 'advanced-ads-page-peel' ),
		],
	]
);

$form->add_field(
	[
		'id'       => 'placement-page-peel-position',
		'type'     => 'position',
		'name'     => $option_name . '[position]',
		'label'    => __( 'Position', 'advanced-ads-page-peel' ),
		'desc'     => __( 'The position on the screen where the page is showing up.', 'advanced-ads-page-peel' ),
		'value'    => isset( $options['position'] ) ? $options['position'] : 'topright',
		'disabled' => [
			'topcenter',
			'centerleft',
			'center',
			'centerright',
			'bottomcenter',
		],
	]
);

$form->add_field(
	[
		'id'    => 'placement-page-peel-start-size',
		'type'  => 'size',
		'name'  => [
			'width'  => $option_name . '[start_width]',
			'height' => $option_name . '[start_height]',
		],
		'label' => __( 'Start size', 'advanced-ads-page-peel' ),
		'desc'  => __( 'The size of the closed corner.', 'advanced-ads-page-peel' ),
		'value' => [
			'width'  => isset( $options['start_width'] ) ? absint( $options['start_width'] ) : 58,
			'height' => isset( $options['start_height'] ) ? absint( $options['start_height'] ) : 58,
		],
	]
);

$form->add_field(
	[
		'id'    => 'placement-page-peel-full-size',
		'type'  => 'size',
		'name'  => [
			'width'  => $option_name . '[full_width]',
			'height' => $option_name . '[full_height]',
		],
		'label' => __( 'Full size', 'advanced-ads-page-peel' ),
		'desc'  => __( 'The size of the opened corner. Leave empty or 0 to use the ad size', 'advanced-ads-page-peel' ),
		'value' => [
			'width'  => isset( $options['full_width'] ) ? absint( $options['full_width'] ) : 0,
			'height' => isset( $options['full_height'] ) ? absint( $options['full_height'] ) : 0,
		],
	]
);

$form->add_field(
	[
		'id'    => 'placement-page-peel-color',
		'type'  => 'color',
		'name'  => $option_name . '[peel_color]',
		'label' => __( 'Page Peel color', 'advanced-ads-page-peel' ),
		'value' => isset( $options['peel_color'] ) ? $options['peel_color'] : '#5d5d5d',
	]
);

// Render the form.
$form->render();
```