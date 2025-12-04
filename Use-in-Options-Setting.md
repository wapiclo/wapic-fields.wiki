## Register Custom Fields on a Options

Create a custom options page with Wapic Fields:

```<?php
/**
 * Example Option Page using Wapic Fields
 *
 * @version 1.1.0
 * @package Wapic_Fields
 */

namespace Wapic_Fields\Example;

if (! defined('ABSPATH')) {
	exit;
}

use Wapic_Fields\Field;

class Example_Option {

	private $id = 'wapic-field-option';

	public function __construct() {
		add_action('admin_menu', array($this, 'register'));
		add_action('admin_init', array($this, 'save'));
	}

	/**
	 * Register Admin Menu Page
	 * 
	 * Creates a settings page under WP Admin with Wapic Fields UI.
	 */
	public function register() {
		add_menu_page(
			esc_html__('Wapic Fields Options Example', 'wapic-field'),
			esc_html__('Wapic Fields', 'wapic-field'),
			'manage_options',
			$this->id,
			array($this, 'render'),
			'dashicons-admin-generic',
			9999
		);
	}

	/**
	 * Render the Settings Page with Tabs & Field Groups
	 */
	public function render() {

		Field::start_controls_panel(
			array(
				'title' => esc_html__('Wapic Fields Options Example', 'wapic-field'),
				'id'    => $this->id,
				'type'  => 'setting',
			)
		);

		Field::add_control(
			array(
				'type'  => 'html',
				'value' => '<p>' . esc_html__('Change the mobile browser address bar color using these settings.', 'wapic-field') . '</p>',
			)
		);

		Field::add_control(
			array(
				'id'    => '_sample_text',
				'type'  => 'text',
				'label' => esc_html__('Text Field', 'wapic-field'),
				'value' => get_option('_sample_text'),
			)
		);

		Field::add_control(
			array(
				'id'    => '_sample_email',
				'type'  => 'email',
				'label' => esc_html__('Email Address', 'wapic-field'),
				'value' => get_option('_sample_email'),
			)
		);

		Field::add_control(
			array(
				'id'         => '_sample_number',
				'type'       => 'number',
				'label'      => esc_html__('Number Field', 'wapic-field'),
				'value'      => get_option('_sample_number'),
				'attributes' => array(
					'min' => 0,
					'max' => 100,
				),
			)
		);

		Field::end_controls_panel(array('type' => 'setting'));
	}

	/**
	 * Sanitize and Save Options
	 */
	public function save() {

		$fields = array(
			'_sample_text'               => 'text',
			'_sample_email'              => 'email',
			'_sample_number'             => 'number',
		);

		foreach ($fields as $field_name => $field_type) {
			register_setting(
				$this->id,
				$field_name,
				array(
					'sanitize_callback' => function ($value, $option = '') use ($field_type, $field_name) {

						if (isset($_POST[$field_name . '_is_hidden']) && $_POST[$field_name . '_is_hidden'] === '1') {
							return Field::sanitize_value($field_type, $value);
						}

						$validation = Field::validate_value($field_type, $value);

						if (! empty($validation)) {
							add_settings_error($this->id, 'validation_error', $validation, 'error');
							return get_option($field_name, '');
						}

						return Field::sanitize_value($field_type, $value);
					},
				)
			);
		}
	}
}
new Example_Option();
```

## Get a Value from a Options Page

To display or retrieve the option values, use the default WordPress get_option() function:

```<?php
$sample_text     = get_option('_sample_text');
$sample_url      = get_option('_sample_url');
$sample_textarea = get_option('_sample_textarea');

// Example output
echo '<p>' . esc_html($sample_text) . '</p>';
echo '<a href="' . esc_url($sample_url) . '">' . esc_html($sample_url) . '</a>';
echo '<div>' . esc_html($sample_textarea) . '</div>';
```
