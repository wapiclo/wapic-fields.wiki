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
				'id'    => '_sample_number',
				'type'  => 'number',
				'label' => esc_html__('Number', 'wapic-fields'),
				'value' => get_post_meta($post->ID, '_sample_number', true),
			)
		);

		Field::end_controls_panel(array('type' => 'metabox'));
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

		if (
			! isset($_POST["{$this->id}_metabox_nonce"]) ||
			! wp_verify_nonce($_POST["{$this->id}_metabox_nonce"], "{$this->id}_metabox_save")
		) {
			return;
		}

		$fields = array(
			'_sample_text'               => 'text',
			'_sample_email'              => 'email',
			'_sample_number'             => 'number',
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

```/**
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
            'id'    => '_sample_email',
            'type'  => 'email',
            'label' => 'Email',
            'value' => $term_id ? get_term_meta($term_id, '_sample_email', true) : '',
        ));

        Field::add_control(array(
            'id'    => '_sample_number',
            'type'  => 'number',
            'label' => 'Number',
            'value' => $term_id ? get_term_meta($term_id, '_sample_number', true) : '',
        ));
    }

    /**
     * Save custom taxonomy fields
     */
    public function save_field($term_id, $tt_id) {

        // Field definitions
        $fields = array(
            '_sample_text'     => 'text',
            '_sample_email'    => 'email',
            '_sample_number'   => 'number',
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

## Options Page Single Row Example

Stores all plugin settings inside a single WordPress option row. This improves performance by reducing database queries, keeps the database clean, and makes the settings easier to manage, cache, export, and remove.

### Why Store Settings in a Single Option Row?

* Saving all settings in one option (as an array) provides several benefits:
* Fewer database queries — only one query to load all settings.
* Better performance — values are automatically cached by WordPress.
* Cleaner database — prevents option bloat and simplifies uninstall.
* Easier maintenance — add or remove fields without creating new options.
* Simpler export/import — all data is stored in a single structured array.

```
if (! defined('ABSPATH')) {
    exit;
}

use \Wapic_Fields\Field;

class OptionsSingleRow {

    private $id = 'wapic-options-single-row';
    private $option_name = '_example_options_single_row';

    /**
     * Get option value with fallback to default
     */
    private function get_option($key, $default = '') {
        $options = get_option($this->option_name, array());
        $default = $default ?? '';
        return isset($options[$key]) ? $options[$key] : $default;
    }

    public function __construct() {
        add_action('admin_menu', array($this, 'register'));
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

        // Register settings
        register_setting(
            $this->id,                 // Option group
            $this->option_name,         // Option name
            array(
                'sanitize_callback' => array($this, 'sanitize_options')
            )
        );
    }

    /**
     * Sanitize all options before saving
     */
    public function sanitize_options($input) {
        // Get current options to preserve any existing values
        $output = get_option($this->option_name, array());

        // Define all fields and their types
        $fields = array(
            'sale_badge' => 'toggle',
            'sale_badge_text' => 'text',
        );

        // Process each field
        foreach ($fields as $field => $type) {

            // For toggle fields, check if they exist in POST (checked = on, not set = off)
            if ($type === 'toggle') {
                $output[$field] = (isset($_POST[$field]) && $_POST[$field] === 'yes') ? 'yes' : 'no';
                continue;
            }

            // For text fields, only update if they exist in POST
            if (isset($_POST[$field])) {
                $value = $_POST[$field];

                // Skip validation if the input is hidden
                if (isset($_POST[$field . '_is_hidden']) && $_POST[$field . '_is_hidden'] === '1') {
                    $output[$field] = Field::sanitize_value($type, $value);
                    continue;
                }

                // Validate and sanitize the value
                $validation = Field::validate_value($type, $value);
                if (empty($validation)) {
                    $output[$field] = Field::sanitize_value($type, $value);
                } else {
                    add_settings_error($this->id, 'validation_error', $validation, 'error');
                }
            }
        }

        return $output;
    }

    /**
     * Render the fields
     */
    public function render() {

        Field::start_controls_panel(
            array(
                'title' => 'Kubelio Settings',
                'id'    => $this->id,
                'type'  => 'setting',
            )
        );

        Field::add_control(
            array(
                'id'    => '_example_toggle',
                'type'  => 'toggle',
                'label' => esc_html__('Example Toogle', 'wapic-fields'),
                'value' => $this->get_option('_example_toggle', 'yes'),
            )
        );

        Field::add_control(
            array(
                'id'    => '_example_text',
                'type'  => 'text',
                'label' => esc_html__('Example Text', 'wapic-fields'),
                'value' => $this->get_option('_example_text', ''),
            )
        );

        Field::end_controls_panel(
            array(
                'type' => 'setting',
            )
        );
    }
}

new OptionsSingleRow();
```

## Displaying Values Stored in a Single Option Row

To retrieve and display settings stored as an array inside a single WordPress option, use the get_option() function.

```
$settings = get_option( '_example_options_single_row', array() );

echo !empty($settings['title'])? $settings['title']: '';
```
### Retrieving Values from a Single Option Row

To simplify accessing values stored inside an option array, you can use a custom helper function like the example below:

```php
if ( ! function_exists( 'wapic_field_get_option' ) ) {
    function wapic_field_get_option( $option_name, $default = null ) {
        // Replace this with the option ID you used when saving the data
        $options = get_option( '_example_options_single_row', array() );
        
        return isset( $options[ $option_name ] ) ? $options[ $option_name ] : $default;
    }
}
```
Make sure to replace _example_options_single_row with the actual option ID you used when storing the settings.

**Usage Example**

Once the helper function is available, you can retrieve any value simply by calling the option key:

`wapic_field_get_option( 'title', 'default' );`

This will return the value of title if it exists, or 'default' if the key is not found.
