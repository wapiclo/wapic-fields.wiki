Wapic Fields allows you to **show or hide fields dynamically** based on the value of another field.  
This feature is useful for adding **conditional logic** in metaboxes, option pages, or term meta fields.

---

In this example, the **URL field** will only appear if the **Toggle field** is set to `yes`.


```php
// 1. Toggle field
		Field::add_control(
			array(
				'id'    => '_sample_toggle_conditional',
				'type'  => 'toggle',
				'label' => esc_html__('Enable Conditional Fields', 'wapic-field'),
				'value' => get_option('_sample_toggle_conditional'),
			)
		);
// 2. URL field that appears conditionally
		Field::add_control(
			array(
				'id'          => '_sample_url_conditional',
				'type'        => 'url',
				'label'       => esc_html__('Conditional URL', 'wapic-field'),
				'description' => esc_html__('This field is required when the toggle is enabled.', 'wapic-field'),
				'value'       => get_option('_sample_url_conditional'),
				'condition'   => array(
					'field' => '_sample_toggle_conditional', // the controlling field
					'value' => 'yes', 				 // show this field only if toggle = "yes"
				),
			)
		);
```