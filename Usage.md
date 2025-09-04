After installation, you can start using Wapic Fields to build custom fields in your WordPress project.
Here are two examples:

## Meta Box Example

Create a custom meta box for the Post edit screen:

```<?php

if (!defined('ABSPATH')) {
    exit;
}

class Costum_Metabox extends \Wapic_Fields\Field {

    private $id = 'wapic-fields-metabox';

    public function __construct() {
        add_action('add_meta_boxes', [$this, 'register']);
        add_action('save_post', [$this, 'save']);
        add_action('admin_notices', [$this, 'notices']);
    }

    /**
     * Display admin notices for validation errors
     */
    public function notices() {
        if (get_current_screen()->base !== 'post' && get_current_screen()->base !== 'edit') {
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
     * Register the meta box
     */
    public function register() {
        add_meta_box(
            $this->id,
            'Wapic Fields Example',
            [$this, 'render'],
            'post',
            'normal',
            'default'
        );
    }

    /**
     * Render fields inside the meta box
     */
    public function render($post) {
        wp_nonce_field("{$this->id}_metabox_save", "{$this->id}_metabox_nonce");

        $this->start_controls_panel([
            'type' => 'metabox'
        ]);

        $this->add_control([
            'id'    => '_sample_text',
            'type'  => 'text',
            'label' => 'Regular Text',
            'value' => get_post_meta($post->ID, '_sample_text', true),
        ]);

        $this->add_control([
            'id'    => '_sample_url',
            'type'  => 'url',
            'label' => 'URL',
            'value' => get_post_meta($post->ID, '_sample_url', true),
        ]);

        $this->add_control([
            'id'    => '_sample_textarea',
            'type'  => 'textarea',
            'label' => 'Textarea',
            'value' => get_post_meta($post->ID, '_sample_textarea', true),
        ]);

        $this->end_controls_panel([
            'type' => 'metabox'
        ]);
    }

    /**
     * Save meta box data with validation
     */
    public function save($post_id) {
        if (defined('DOING_AUTOSAVE') && DOING_AUTOSAVE) return;
        if (!current_user_can('edit_post', $post_id)) return;
        if (!isset($_POST["{$this->id}_metabox_nonce"]) || !wp_verify_nonce($_POST["{$this->id}_metabox_nonce"], "{$this->id}_metabox_save")) return;

        $fields = [
            '_sample_text'      => 'text',
            '_sample_url'       => 'url',
            '_sample_textarea'  => 'textarea',
        ];

        $error_message = [];

        foreach ($fields as $key => $type) {
            if (isset($_POST[$key])) {
                $value = $_POST[$key];
                $validation = $this->validate_value($type, $value);

                if (!empty($validation)) {
                    $error_message[] = $validation;
                } else {
                    $sanitized = $this->sanitize_value($type, $value);
                    update_post_meta($post_id, $key, $sanitized);
                }
            } else {
                if ($type === 'toggle') {
                    update_post_meta($post_id, $key, 'no');
                } elseif ($type === 'checkbox') {
                    update_post_meta($post_id, $key, []);
                } else {
                    delete_post_meta($post_id, $key);
                }
            }
        }

        if (!empty($error_message)) {
            set_transient("{$this->id}_metabox_messages", $error_message, 30);
        }
    }
}

// Initialize the meta box
new Costum_Metabox();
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
class Custom_Option extends \Wapic_Fields\Field {
    private $id = 'wapic-field-option';

    public function __construct() {
        add_action('admin_menu', [$this, 'register']);
        add_action('admin_init', [$this, 'save']);
    }

    public function register() {
        add_menu_page(
            'Wapic Fields Example',
            'Wapic Fields',
            'manage_options',
            $this->id,
            [$this, 'render'],
            'dashicons-admin-generic',
            9999
        );
    }

    public function render() {
        $this->start_controls_panel([
            'type' => 'option'
        ]);

        $this->add_control([
            'id'    => '_sample_text',
            'type'  => 'text',
            'label' => 'Regular Text',
            'value' => get_option('_sample_text'),
        ]);

        $this->add_control([
            'id'    => '_sample_url',
            'type'  => 'url',
            'label' => 'URL',
            'value' => get_option('_sample_url'),
        ]);

        $this->add_control([
            'id'    => '_sample_textarea',
            'type'  => 'textarea',
            'label' => 'Textarea',
            'value' => get_option('_sample_textarea'),
        ]);

        $this->end_controls_panel([
            'type' => 'option'
        ]);
    }

    public function save() {
        $fields = [
            '_sample_text'      => 'text',
            '_sample_url'       => 'url',
            '_sample_textarea'  => 'textarea',
        ];

        foreach ($fields as $field_name => $field_type) {
            register_setting($this->id, $field_name, [
                'sanitize_callback' => function ($value, $option = '') use ($field_type, $field_name) {
                    if (isset($_POST[$field_name . '_is_hidden']) && $_POST[$field_name . '_is_hidden'] === '1') {
                        return $this->sanitize_value($field_type, $value);
                    }

                    $validation = $this->validate_value($field_type, $value);

                    if (!empty($validation)) {
                        add_settings_error($this->id, 'validation_error', $validation, 'error');
                        return get_option($field_name, '');
                    } else {
                        return $this->sanitize_value($field_type, $value);
                    }
                },
            ]);
        }
    }
}

new Custom_Option();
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

```php

class Custom_Taxonomy extends \Wapic_Fields\Field {
    private $id = 'category';

    public function __construct() {
        // Add field
        add_action('category_add_form_fields', array($this, 'add_field'));
        add_action('category_edit_form_fields', array($this, 'edit_field'));

        // Save field
        add_action('created_category', array($this, 'save_field'), 10, 2);
        add_action('edited_category', array($this, 'save_field'), 10, 2);

        // Notices
        add_action('admin_notices', [$this, 'notices']);
    }

    /**
     * Display admin notices for taxonomy
     */
    public function notices() {

        // Hanya tampil di halaman taxonomy category
        if (!isset($_GET['taxonomy']) || $_GET['taxonomy'] !== $this->id) {
            return;
        }
        // Get stored messages
        $messages = get_transient("{$this->id}_taxonomy_messages");

        if ($messages && is_array($messages)) {
            echo '<div class="notice notice-error is-dismissible">';
            foreach ($messages as $message) {
                echo '<p>' . esc_html($message) . '</p>';
            }
            echo '</div>';

            // Clear the transient
            delete_transient("{$this->id}_taxonomy_messages");
        }
    }

    /**
     * Field for Add Term screen
     */
    public function add_field($taxonomy) {
        $this->render_field();
    }

    /**
     * Field for Edit Term screen
     */
    public function edit_field($term) {
        $this->render_field($term->term_id);
    }

    /**
     * Common controls
     */
    private function render_field($term_id = 0) {


        $this->add_control([
            'id'    => '_sample_text',
            'type'  => 'text',
            'label' => 'Regular Text',
            'value' =>  $term_id ? get_term_meta($term_id, '_sample_text', true) : '',
        ]);

        $this->add_control([
            'id'    => '_sample_url',
            'type'  => 'url',
            'label' => 'URL',
            'value' => $term_id ? get_term_meta($term_id, '_sample_url', true) : '',
        ]);

        $this->add_control([
            'id'    => '_sample_textarea',
            'type'  => 'textarea',
            'label' => 'Textarea',
            'value' => $term_id ? get_term_meta($term_id, '_sample_textarea', true) : '',
        ]);

    }

    /**
     * Save field
     */
    public function save_field($term_id, $tt_id) {
        $fields = [
            '_sample_text'      => 'text',
            '_sample_url'       => 'url',
            '_sample_textarea'  => 'textarea',
        ];

        $error_message = array();

        foreach ($fields as $key => $type) {
            if (isset($_POST[$key])) {
                $value = $_POST[$key];
                $validation = $this->validate_value($type, $value);

                if (!empty($validation)) {
                    $error_message[] = $validation;
                } else {
                    $sanitized = $this->sanitize_value($type, $value);
                    update_term_meta($term_id, $key, $sanitized);
                }
            } else {
                delete_term_meta($term_id, $key);
            }
        }

        // Simpan semua error sekali saja
        if (!empty($error_message)) {
            set_transient("{$this->id}_taxonomy_messages", $error_message, 30);
        }
    }
}

// Init class
new Custom_Taxonomy();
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
