After installation, you can start using Wapic Fields to build custom fields in your WordPress project.
Here are two examples:

## Meta Box Example

Create a custom meta box for the Post edit screen:
```<?php
/**
 * Example Meta Box using Wapic Fields
 *
 * This file demonstrates how to create a custom meta box
 * with various field types using the Wapic Fields library.
 *
 * @package Wapic_Fields
 */
namespace Wapic_Fields\Example;

if (! defined('ABSPATH')) {
	exit;
}

use Wapic_Fields\Field;

class Example_Meta {

	private $id = 'wapic-fields-metabox';

	public function __construct() {
		add_action('add_meta_boxes', array($this, 'register'));
		add_action('save_post', array($this, 'save'));
		add_action('admin_notices', array($this, 'notices'));
	}

	/**
	 * Display admin notices for the metabox.
	 *
	 * Shows validation messages when saving fails.
	 */
	public function notices() {

		$current_screen = get_current_screen();

		if ($current_screen->base !== 'post' && $current_screen->base !== 'edit') {
			return;
		}

		$messages = get_transient("{$this->id}_metabox_messages");

		if ($messages && is_array($messages)) {
			echo '<div class="notice notice-error is-dismissible">';
			foreach ($messages as $message) {
				echo '<p>' . esc_html($message) . '</p>';
			}
			echo '</div>';
			delete_transient("{$this->id}_metabox_messages");
		}
	}

	/**
	 * Register the metabox for Posts.
	 */
	public function register() {
		add_meta_box(
			$this->id,
			esc_html__('Wapic Fields Example', 'wapic-fields'),
			array($this, 'render'),
			'post',
			'normal',
			'default'
		);
	}

	/**
	 * Render the metabox content and fields.
	 */
	public function render($post) {

		wp_nonce_field("{$this->id}_metabox_save", "{$this->id}_metabox_nonce");

		Field::start_controls_panel(
			array(
				'title' => esc_html__('Wapic Fields Example', 'wapic-fields'),
				'id'    => $this->id,
				'type'  => 'metabox',
			)
		);

		// Tabs
		Field::start_controls_section(
			array(
				'general'     => esc_html__('General', 'wapic-fields'),
				'conditional' => esc_html__('Conditional', 'wapic-fields'),
				'advanced'    => esc_html__('Advanced', 'wapic-fields'),
			)
		);

		// General Tab
		Field::start_controls_group(array('id' => 'general'));
		$this->group_controls_general($post);
		Field::end_controls_group();

		// Conditional Tab
		Field::start_controls_group(array('id' => 'conditional'));
		$this->group_controls_conditional($post);
		Field::end_controls_group();

		// Advanced Tab
		Field::start_controls_group(array('id' => 'advanced'));
		$this->group_controls_advanced($post);
		Field::end_controls_group();

		// End Tabs
		Field::end_controls_section();

		Field::end_controls_panel(array('type' => 'metabox'));
	}

	/**
	 * General Fields
	 */
	private function group_controls_general($post) {

		Field::add_control(
			array(
				'type'  => 'html',
				'value' => '<p>' . esc_html__('This section contains basic example fields.', 'wapic-fields') . '</p>',
			)
		);

		Field::add_control(
			array(
				'id'    => '_sample_text',
				'type'  => 'text',
				'label' => esc_html__('Text Field', 'wapic-fields'),
				'value' => get_post_meta($post->ID, '_sample_text', true),
			)
		);

		Field::add_control(
			array(
				'id'    => '_sample_email',
				'type'  => 'email',
				'label' => esc_html__('Email Address', 'wapic-fields'),
				'value' => get_post_meta($post->ID, '_sample_email', true),
			)
		);

		Field::add_control(
			array(
				'id'    => '_sample_phone',
				'type'  => 'phone',
				'label' => esc_html__('Phone Number', 'wapic-fields'),
				'value' => get_post_meta($post->ID, '_sample_phone', true),
			)
		);

		Field::add_control(
			array(
				'id'    => '_sample_number',
				'type'  => 'number',
				'label' => esc_html__('Number', 'wapic-fields'),
				'value' => get_post_meta($post->ID, '_sample_number', true),
			)
		);

		Field::add_control(
			array(
				'id'    => '_sample_url',
				'type'  => 'url',
				'label' => esc_html__('URL', 'wapic-fields'),
				'value' => get_post_meta($post->ID, '_sample_url', true),
			)
		);

		Field::add_control(
			array(
				'id'    => '_sample_textarea',
				'type'  => 'textarea',
				'label' => esc_html__('Textarea', 'wapic-fields'),
				'value' => get_post_meta($post->ID, '_sample_textarea', true),
			)
		);

		Field::add_control(
			array(
				'id'      => '_sample_select',
				'type'    => 'select',
				'label'   => esc_html__('Select Field', 'wapic-fields'),
				'options' => array(
					'option_1' => esc_html__('Option 1', 'wapic-fields'),
					'option_2' => esc_html__('Option 2', 'wapic-fields'),
					'option_3' => esc_html__('Option 3', 'wapic-fields'),
				),
				'value'   => get_post_meta($post->ID, '_sample_select', true),
			)
		);

		Field::add_control(
			array(
				'id'      => '_sample_checkbox',
				'type'    => 'checkbox',
				'label'   => esc_html__('Checkbox Options', 'wapic-fields'),
				'options' => array(
					'option_1' => esc_html__('Option 1', 'wapic-fields'),
					'option_2' => esc_html__('Option 2', 'wapic-fields'),
					'option_3' => esc_html__('Option 3', 'wapic-fields'),
				),
				'value'   => get_post_meta($post->ID, '_sample_checkbox', true),
			)
		);

		Field::add_control(
			array(
				'id'      => '_sample_radio',
				'type'    => 'radio',
				'label'   => esc_html__('Radio Options', 'wapic-fields'),
				'options' => array(
					'option_1' => esc_html__('Option 1', 'wapic-fields'),
					'option_2' => esc_html__('Option 2', 'wapic-fields'),
					'option_3' => esc_html__('Option 3', 'wapic-fields'),
				),
				'value'   => get_post_meta($post->ID, '_sample_radio', true),
			)
		);
	}

	/**
	 * Conditional Fields
	 */
	private function group_controls_conditional($post) {

		Field::add_control(
			array(
				'id'          => '_sample_text_required',
				'type'        => 'text',
				'label'       => esc_html__('Required Text Field', 'wapic-fields'),
				'description' => esc_html__('This field is required.', 'wapic-fields'),
				'value'       => get_post_meta($post->ID, '_sample_text_required', true),
				'required'    => true,
			)
		);

		Field::add_control(
			array(
				'id'    => '_sample_price',
				'type'  => 'number',
				'label' => esc_html__('Regular Price', 'wapic-fields'),
				'class' => 'regular-price',
				'value' => get_post_meta($post->ID, '_sample_price', true),
			)
		);

		Field::add_control(
			array(
				'id'          => '_sample_sale_price',
				'type'        => 'number',
				'label'       => esc_html__('Sale Price', 'wapic-fields'),
				'class'       => 'sale-price',
				'description' => esc_html__('Sale price must be lower than regular price.', 'wapic-fields'),
				'value'       => get_post_meta($post->ID, '_sample_sale_price', true),
			)
		);

		Field::add_control(
			array(
				'id'    => '_sample_toggle_conditional',
				'type'  => 'toggle',
				'label' => esc_html__('Enable Conditional Field', 'wapic-fields'),
				'value' => get_post_meta($post->ID, '_sample_toggle_conditional', true),
			)
		);

		Field::add_control(
			array(
				'id'          => '_sample_select_conditional',
				'type'        => 'select',
				'label'       => esc_html__('Conditional Select', 'wapic-fields'),
				'description' => esc_html__('This field is required when the toggle is enabled.', 'wapic-fields'),
				'options'     => array(
					'option_1' => esc_html__('Option 1', 'wapic-fields'),
					'option_2' => esc_html__('Option 2', 'wapic-fields'),
					'option_3' => esc_html__('Option 3', 'wapic-fields'),
				),
				'value'       => get_post_meta($post->ID, '_sample_select_conditional', true),
				'condition'   => array(
					'field' => '_sample_toggle_conditional',
					'value' => 'yes',
				),
			)
		);
	}

	/**
	 * Advanced Fields
	 */
	private function group_controls_advanced($post) {

		Field::add_control(
			array(
				'id'          => '_sample_image',
				'type'        => 'image',
				'label'       => esc_html__('Image Field', 'wapic-fields'),
				'description' => esc_html__('Upload or select an image.', 'wapic-fields'),
				'value'       => get_post_meta($post->ID, '_sample_image', true),
			)
		);

		Field::add_control(
			array(
				'id'          => '_sample_gallery',
				'type'        => 'gallery',
				'label'       => esc_html__('Gallery Field', 'wapic-fields'),
				'description' => esc_html__('Select multiple images for the gallery.', 'wapic-fields'),
				'value'       => get_post_meta($post->ID, '_sample_gallery', true),
			)
		);

		Field::add_control(
			array(
				'id'          => '_sample_file',
				'type'        => 'file',
				'label'       => esc_html__('File Upload', 'wapic-fields'),
				'description' => esc_html__('Upload a file.', 'wapic-fields'),
				'value'       => get_post_meta($post->ID, '_sample_file', true),
			)
		);

		Field::add_control(
			array(
				'id'          => '_sample_toggle',
				'type'        => 'toggle',
				'label'       => esc_html__('Toggle Field', 'wapic-fields'),
				'description' => esc_html__('Enable or disable the toggle.', 'wapic-fields'),
				'value'       => get_post_meta($post->ID, '_sample_toggle', true),
			)
		);

		Field::add_control(
			array(
				'id'          => '_sample_date',
				'type'        => 'date',
				'label'       => esc_html__('Date Picker', 'wapic-fields'),
				'description' => esc_html__('Select a date.', 'wapic-fields'),
				'value'       => get_post_meta($post->ID, '_sample_date', true),
			)
		);

		Field::add_control(
			array(
				'id'          => '_sample_color',
				'type'        => 'color',
				'label'       => esc_html__('Color Picker', 'wapic-fields'),
				'description' => esc_html__('Select a color.', 'wapic-fields'),
				'value'       => get_post_meta($post->ID, '_sample_color', true),
			)
		);

		Field::add_control(
			array(
				'id'         => '_sample_select2',
				'type'       => 'select2',
				'label'      => esc_html__('Select2 Field', 'wapic-fields'),
				'value'      => get_post_meta($post->ID, '_sample_select2', true),
				'options'    => array(
					'option1'  => esc_html__('Option 1', 'wapic-fields'),
					'option2'  => esc_html__('Option 2', 'wapic-fields'),
					'option3'  => esc_html__('Option 3', 'wapic-fields'),
					'option4'  => esc_html__('Option 4', 'wapic-fields'),
					'option5'  => esc_html__('Option 5', 'wapic-fields'),
					'option6'  => esc_html__('Option 6', 'wapic-fields'),
					'option7'  => esc_html__('Option 7', 'wapic-fields'),
					'option8'  => esc_html__('Option 8', 'wapic-fields'),
					'option9'  => esc_html__('Option 9', 'wapic-fields'),
					'option10' => esc_html__('Option 10', 'wapic-fields'),
				),
				'attributes' => array(
					'multiple'    => true,
					'placeholder' => esc_html__('Select options...', 'wapic-fields'),
					'allow_clear' => true,
				),
			)
		);

		Field::add_control(
			array(
				'id'          => '_sample_editor',
				'type'        => 'editor',
				'label'       => esc_html__('Content Editor', 'wapic-fields'),
				'description' => esc_html__('WordPress rich text editor field.', 'wapic-fields'),
				'value'       => get_post_meta($post->ID, '_sample_editor', true),
			)
		);
	}

	/**
	 * Save meta box fields with sanitization and validation
	 */
	public function save($post_id) {

		if (defined('DOING_AUTOSAVE') && DOING_AUTOSAVE) {
			return;
		}

		if (! current_user_can('edit_post', $post_id)) {
			return;
		}

		if (! isset($_POST["{$this->id}_metabox_nonce"]) ||
			! wp_verify_nonce($_POST["{$this->id}_metabox_nonce"], "{$this->id}_metabox_save")
		) {
			return;
		}

		$fields = array(
			'_sample_text'               => 'text',
			'_sample_email'              => 'email',
			'_sample_phone'              => 'phone',
			'_sample_number'             => 'number',
			'_sample_url'                => 'url',
			'_sample_textarea'           => 'textarea',
			'_sample_select'             => 'select',
			'_sample_checkbox'           => 'checkbox',
			'_sample_radio'              => 'radio',
			'_sample_text_required'      => 'text',
			'_sample_price'              => 'number',
			'_sample_sale_price'         => 'number',
			'_sample_toggle_conditional' => 'toggle',
			'_sample_select_conditional' => 'select',
			'_sample_image'              => 'image',
			'_sample_gallery'            => 'gallery',
			'_sample_file'               => 'file',
			'_sample_toggle'             => 'toggle',
			'_sample_date'               => 'date',
			'_sample_color'              => 'color',
			'_sample_select2'            => 'select2',
			'_sample_editor'             => 'editor',
		);

		$error_message = array();

		foreach ($fields as $key => $type) {

			if (isset($_POST[$key])) {

				$value      = $_POST[$key];
				$validation = Field::validate_value($type, $value);

				if (! empty($validation)) {
					$error_message[] = $validation;
				} else {
					$sanitized = Field::sanitize_value($type, $value);
					update_post_meta($post_id, $key, $sanitized);
				}

			} elseif ($type === 'toggle') {
				update_post_meta($post_id, $key, 'no');

			} elseif ($type === 'checkbox') {
				update_post_meta($post_id, $key, array());

			} else {
				delete_post_meta($post_id, $key);
			}
		}

		if (! empty($error_message)) {
			set_transient("{$this->id}_metabox_messages", $error_message, 30);
		}
	}
}

// Initialize the meta box
new Example_Meta();
```

## How to Use (Meta Box)

To display or retrieve the saved field values, use the default WordPress functions:

```<?php
// Inside The Loop
$sample_text     = get_post_meta(get_the_ID(), '_sample_text', true);
$sample_url      = get_post_meta(get_the_ID(), '_sample_url', true);
$sample_textarea = get_post_meta(get_the_ID(), '_sample_textarea', true);

// Example output
echo '<p>' . esc_html($sample_text) . '</p>';
echo '<a href="' . esc_url($sample_url) . '">' . esc_html($sample_url) . '</a>';
echo '<div>' . esc_html($sample_textarea) . '</div>';
```

## Options Page Example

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

		// Start Tabs
		Field::start_controls_section(
			array(
				'general'     => esc_html__('General', 'wapic-field'),
				'conditional' => esc_html__('Conditional', 'wapic-field'),
				'advanced'    => esc_html__('Advanced', 'wapic-field'),
			)
		);

		/* -------------------------
		 * General Tab
		 * ------------------------- */
		Field::start_controls_group(array('id' => 'general'));
		$this->group_controls_general();
		Field::end_controls_group();

		/* -------------------------
		 * Conditional Tab
		 * ------------------------- */
		Field::start_controls_group(array('id' => 'conditional'));
		$this->group_controls_conditional();
		Field::end_controls_group();

		/* -------------------------
		 * Advanced Tab
		 * ------------------------- */
		Field::start_controls_group(array('id' => 'advanced'));
		$this->group_controls_advanced();
		Field::end_controls_group();

		// End Tabs
		Field::end_controls_section();

		Field::end_controls_panel(array('type' => 'setting'));
	}

	/**
	 * General Tab Fields
	 */
	private function group_controls_general() {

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
				'id'    => '_sample_phone',
				'type'  => 'phone',
				'label' => esc_html__('Phone Number', 'wapic-field'),
				'value' => get_option('_sample_phone'),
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

		Field::add_control(
			array(
				'id'    => '_sample_url',
				'type'  => 'url',
				'label' => esc_html__('Website URL', 'wapic-field'),
				'value' => get_option('_sample_url'),
			)
		);

		Field::add_control(
			array(
				'id'    => '_sample_textarea',
				'type'  => 'textarea',
				'label' => esc_html__('Textarea', 'wapic-field'),
				'value' => get_option('_sample_textarea'),
			)
		);

		Field::add_control(
			array(
				'id'      => '_sample_select',
				'type'    => 'select',
				'label'   => esc_html__('Dropdown Select', 'wapic-field'),
				'options' => array(
					'option_1' => esc_html__('Option 1', 'wapic-field'),
					'option_2' => esc_html__('Option 2', 'wapic-field'),
					'option_3' => esc_html__('Option 3', 'wapic-field'),
				),
				'value'   => get_option('_sample_select'),
			)
		);

		Field::add_control(
			array(
				'id'      => '_sample_checkbox',
				'type'    => 'checkbox',
				'label'   => esc_html__('Checkbox Options', 'wapic-field'),
				'options' => array(
					'option_1' => esc_html__('Option 1', 'wapic-field'),
					'option_2' => esc_html__('Option 2', 'wapic-field'),
					'option_3' => esc_html__('Option 3', 'wapic-field'),
				),
				'value' => get_option('_sample_checkbox'),
			)
		);

		Field::add_control(
			array(
				'id'      => '_sample_radio',
				'type'    => 'radio',
				'label'   => esc_html__('Radio Options', 'wapic-field'),
				'options' => array(
					'option_1' => esc_html__('Option 1', 'wapic-field'),
					'option_2' => esc_html__('Option 2', 'wapic-field'),
					'option_3' => esc_html__('Option 3', 'wapic-field'),
				),
				'value' => get_option('_sample_radio'),
			)
		);
	}

	/**
	 * Conditional Tab Fields
	 */
	private function group_controls_conditional() {

		Field::add_control(
			array(
				'id'          => '_sample_text_required',
				'type'        => 'text',
				'label'       => esc_html__('Required Text Field', 'wapic-field'),
				'description' => esc_html__('This field must not be empty.', 'wapic-field'),
				'value'       => get_option('_sample_text_required'),
				'required'    => true,
			)
		);

		Field::add_control(
			array(
				'id'    => '_sample_price',
				'type'  => 'number',
				'label' => esc_html__('Regular Price', 'wapic-field'),
				'class' => 'regular-price',
				'value' => get_option('_sample_price'),
			)
		);

		Field::add_control(
			array(
				'id'          => '_sample_sale_price',
				'type'        => 'number',
				'label'       => esc_html__('Sale Price', 'wapic-field'),
				'class'       => 'sale-price',
				'description' => esc_html__('Sale price must be lower than the regular price.', 'wapic-field'),
				'value'       => get_option('_sample_sale_price'),
			)
		);

		Field::add_control(
			array(
				'id'    => '_sample_toggle_conditional',
				'type'  => 'toggle',
				'label' => esc_html__('Enable Conditional Fields', 'wapic-field'),
				'value' => get_option('_sample_toggle_conditional'),
			)
		);

		Field::add_control(
			array(
				'id'          => '_sample_url_conditional',
				'type'        => 'url',
				'label'       => esc_html__('Conditional URL', 'wapic-field'),
				'description' => esc_html__('This field is required when the toggle is enabled.', 'wapic-field'),
				'value'       => get_option('_sample_url_conditional'),
				'condition'   => array(
					'field' => '_sample_toggle_conditional',
					'value' => 'yes',
				),
			)
		);

		Field::add_control(
			array(
				'id'          => '_sample_select_conditional',
				'type'        => 'select',
				'label'       => esc_html__('Conditional Select', 'wapic-field'),
				'description' => esc_html__('Visible only when the conditional toggle is enabled.', 'wapic-field'),
				'options'     => array(
					'option_1' => esc_html__('Option 1', 'wapic-field'),
					'option_2' => esc_html__('Option 2', 'wapic-field'),
					'option_3' => esc_html__('Option 3', 'wapic-field'),
				),
				'value'     => get_option('_sample_select_conditional'),
				'condition' => array(
					'field' => '_sample_toggle_conditional',
					'value' => 'yes',
				),
			)
		);
	}

	/**
	 * Advanced Tab Fields
	 */
	private function group_controls_advanced() {

		Field::add_control(
			array(
				'id'          => '_sample_image',
				'type'        => 'image',
				'label'       => esc_html__('Image Upload', 'wapic-field'),
				'description' => esc_html__('Upload a single image.', 'wapic-field'),
				'value'       => get_option('_sample_image'),
			)
		);

		Field::add_control(
			array(
				'id'          => '_sample_gallery',
				'type'        => 'gallery',
				'label'       => esc_html__('Image Gallery', 'wapic-field'),
				'description' => esc_html__('Upload multiple images.', 'wapic-field'),
				'value'       => get_option('_sample_gallery'),
			)
		);

		Field::add_control(
			array(
				'id'          => '_sample_file',
				'type'        => 'file',
				'label'       => esc_html__('File Upload', 'wapic-field'),
				'description' => esc_html__('Upload any file type.', 'wapic-field'),
				'value'       => get_option('_sample_file'),
			)
		);

		Field::add_control(
			array(
				'id'          => '_sample_toggle',
				'type'        => 'toggle',
				'label'       => esc_html__('Toggle Switch', 'wapic-field'),
				'description' => esc_html__('Simple on/off switch.', 'wapic-field'),
				'value'       => get_option('_sample_toggle'),
			)
		);

		Field::add_control(
			array(
				'id'          => '_sample_color',
				'type'        => 'color',
				'label'       => esc_html__('Color Picker', 'wapic-field'),
				'description' => esc_html__('Pick a color.', 'wapic-field'),
				'value'       => get_option('_sample_color'),
			)
		);

		Field::add_control(
			array(
				'id'          => '_sample_date',
				'type'        => 'date',
				'label'       => esc_html__('Date Picker', 'wapic-field'),
				'description' => esc_html__('Select a date.', 'wapic-field'),
				'value'       => get_option('_sample_date'),
			)
		);

		Field::add_control(
			array(
				'id'         => '_sample_select2',
				'type'       => 'select2',
				'label'      => esc_html__('Multi Select', 'wapic-field'),
				'value'      => get_option('_sample_select2'),
				'options'    => array(
					'option1'  => esc_html__('Option 1', 'wapic-field'),
					'option2'  => esc_html__('Option 2', 'wapic-field'),
					'option3'  => esc_html__('Option 3', 'wapic-field'),
					'option4'  => esc_html__('Option 4', 'wapic-field'),
					'option5'  => esc_html__('Option 5', 'wapic-field'),
					'option6'  => esc_html__('Option 6', 'wapic-field'),
					'option7'  => esc_html__('Option 7', 'wapic-field'),
					'option8'  => esc_html__('Option 8', 'wapic-field'),
					'option9'  => esc_html__('Option 9', 'wapic-field'),
					'option10' => esc_html__('Option 10', 'wapic-field'),
				),
				'attributes' => array(
					'multiple'    => true,
					'placeholder' => esc_html__('Select one or more options...', 'wapic-field'),
					'allow_clear' => true,
				),
			)
		);

		Field::add_control(
			array(
				'id'          => '_sample_editor',
				'type'        => 'editor',
				'label'       => esc_html__('Content Editor', 'wapic-field'),
				'description' => esc_html__('Rich text editor with full WP editor tools.', 'wapic-field'),
				'value'       => get_option('_sample_editor'),
			)
		);
	}

	/**
	 * Sanitize and Save Options
	 */
	public function save() {

		$fields = array(
			'_my_repeater'               => 'repeater',
			'_sample_text'               => 'text',
			'_sample_email'              => 'email',
			'_sample_phone'              => 'phone',
			'_sample_number'             => 'number',
			'_sample_url'                => 'url',
			'_sample_textarea'           => 'textarea',
			'_sample_select'             => 'select',
			'_sample_checkbox'           => 'checkbox',
			'_sample_radio'              => 'radio',
			'_sample_text_required'      => 'text',
			'_sample_price'              => 'number',
			'_sample_sale_price'         => 'number',
			'_sample_toggle_conditional' => 'toggle',
			'_sample_select_conditional' => 'select',
			'_sample_image'              => 'image',
			'_sample_gallery'            => 'gallery',
			'_sample_file'               => 'file',
			'_sample_toggle'             => 'toggle',
			'_sample_date'               => 'date',
			'_sample_color'              => 'color',
			'_sample_select2'            => 'select2',
			'_sample_editor'             => 'editor',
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

## How to Use (Options Page)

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

## Taxonomy Example

Create a custom taxonomy field with Wapic Fields:

```<?php
/**
 * CustomTaxonomy
 *
 * Example of adding custom fields to taxonomy (Category)
 * with validation, sanitization, notices, and consistent structure.
 */

namespace Wapic_Fields\Example;

if (! defined('ABSPATH')) {
    exit;
}

use Wapic_Fields\Field;

class Example_Taxonomy {

    /**
     * Taxonomy slug
     * @var string
     */
    private $id = 'category';

    public function __construct() {

        // Display fields
        add_action('category_add_form_fields', array($this, 'add_field'));
        add_action('category_edit_form_fields', array($this, 'edit_field'));

        // Save fields
        add_action('created_category', array($this, 'save_field'), 10, 2);
        add_action('edited_category', array($this, 'save_field'), 10, 2);

        // Display notices if validation errors occur
        add_action('admin_notices', array($this, 'notices'));
    }

    /**
     * Display taxonomy admin notices
     */
    public function notices() {

        // Tampilkan hanya di halaman taxonomy ini
        if (! isset($_GET['taxonomy']) || $_GET['taxonomy'] !== $this->id) {
            return;
        }

        $messages = get_transient("{$this->id}_taxonomy_messages");

        if (! $messages || ! is_array($messages)) {
            return;
        }

        echo '<div class="notice notice-error is-dismissible">';
        foreach ($messages as $message) {
            echo '<p>' . esc_html($message) . '</p>';
        }
        echo '</div>';

        delete_transient("{$this->id}_taxonomy_messages");
    }

    /**
     * Add term screen (Add New Category)
     */
    public function add_field($taxonomy) {
        $this->render_fields();
    }

    /**
     * Edit term screen (Edit Category)
     */
    public function edit_field($term) {
        $this->render_fields($term->term_id);
    }

    /**
     * Render all form fields for taxonomy
     * Reusable for Add + Edit screens
     */
    private function render_fields($term_id = 0) {

        Field::add_control(array(
            'id'    => '_sample_text',
            'type'  => 'text',
            'label' => 'Text',
            'value' => $term_id ? get_term_meta($term_id, '_sample_text', true) : '',
        ));

        Field::add_control(array(
            'id'    => '_sample_number',
            'type'  => 'number',
            'label' => 'Number',
            'value' => $term_id ? get_term_meta($term_id, '_sample_number', true) : '',
        ));

        Field::add_control(array(
            'id'    => '_sample_email',
            'type'  => 'email',
            'label' => 'Email',
            'value' => $term_id ? get_term_meta($term_id, '_sample_email', true) : '',
        ));

        Field::add_control(array(
            'id'    => '_sample_textarea',
            'type'  => 'textarea',
            'label' => 'Textarea',
            'value' => $term_id ? get_term_meta($term_id, '_sample_textarea', true) : '',
        ));

        Field::add_control(array(
            'id'          => '_sample_image',
            'type'        => 'image',
            'label'       => 'Image',
            'description' => 'Upload an image',
            'value'       => $term_id ? get_term_meta($term_id, '_sample_image', true) : '',
        ));

        Field::add_control(array(
            'id'    => '_sample_color',
            'type'  => 'color',
            'label' => 'Color',
            'value' => $term_id ? get_term_meta($term_id, '_sample_color', true) : '',
        ));
    }

    /**
     * Save custom taxonomy fields
     */
    public function save_field($term_id, $tt_id) {

        // Field definitions
        $fields = array(
            '_sample_text'     => 'text',
            '_sample_textarea' => 'textarea',
            '_sample_image'    => 'image',
            '_sample_color'    => 'color',
            '_sample_number'   => 'number',
            '_sample_email'    => 'email',
        );

        $errors = array();

        foreach ($fields as $key => $type) {

            // Field exists → validate & save
            if (isset($_POST[$key])) {

                $value      = $_POST[$key];
                $validation = Field::validate_value($type, $value);

                if (! empty($validation)) {
                    $errors[] = $validation;
                } else {
                    $sanitized = Field::sanitize_value($type, $value);
                    update_term_meta($term_id, $key, $sanitized);
                }

            } else {
                // Field removed → delete meta
                delete_term_meta($term_id, $key);
            }
        }

        // Save errors into transient once
        if (! empty($errors)) {
            set_transient("{$this->id}_taxonomy_messages", $errors, 30);
        }
    }
}
// Init class
new Example_Taxonomy();
```

## How to Use (Taxonomy)

To display or retrieve the taxonomy values, use the default WordPress get_term_meta() function:

```php
$sample_text     = get_term_meta(get_term_id(), '_sample_text', true);
$sample_url      = get_term_meta(get_term_id(), '_sample_url', true);
$sample_textarea = get_term_meta(get_term_id(), '_sample_textarea', true);

// Example output
echo '<p>' . esc_html($sample_text) . '</p>';
echo '<a href="' . esc_url($sample_url) . '">' . esc_html($sample_url) . '</a>';
echo '<div>' . esc_html($sample_textarea) . '</div>';
```
