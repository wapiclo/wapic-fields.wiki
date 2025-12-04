## Register Metabox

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

## Get a Value from a Metabox

To display or retrieve the saved field values, you can use the default WordPress functions:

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