## Usage

### Options Page
```php
class CustomOption extends \Wapic_Fields\Field {
    private $id = 'wapic-field-option';

    public function __construct() {
        add_action('admin_menu', [$this, 'register']);
        add_action('admin_init', [$this, 'save']);
    }

    public function register() {
        add_menu_page(
            'Wapic Fields Example',                // Page title
            'Wapic Fields',                // Menu title
            'manage_options',                // Capability
            $this->id,                 // Menu slug
            [$this, 'render'],  // Callback
            'dashicons-admin-generic',       // Icon
            9999                             // Position
        );
    }

    public function render() {
        $this->start_controls_panel([
            'type' => 'option'
        ]);

           $this->add_control([
            'id'          => '_sample_text',
            'type'        => 'text',
            'label'       => 'Regular Text',
            'value'       => get_option('_sample_text'),
        ]);

        $this->add_control([
            'id'          => '_sample_url',
            'type'        => 'url',
            'label'       => 'URL',
            'value'       => get_option('_sample_url'),
        ]);

        $this->add_control([
            'id'          => '_sample_textarea',
            'type'        => 'textarea',
            'label'       => 'Textarea',
            'value'       => get_option('_sample_textarea'),
        ]);

        $this->end_controls_panel();
    }

     public function save() {
        // First, ensure the options exist with autoload = 'no'
        $fields = [
            '_sample_text'      => 'text',
            '_sample_url'       => 'url',
            '_sample_textarea'  => 'textarea',
        ];


        foreach ($fields as $field_name => $field_type) {
            register_setting($this->id, $field_name, [
                'sanitize_callback' => function ($value, $option = '') use ($field_type, $field_name) {
                    // Skip validation if the input is hidden
                    if (isset($_POST[$field_name . '_is_hidden']) && $_POST[$field_name . '_is_hidden'] === '1') {
                        return $this->sanitize_value($field_type, $value);
                    }

                    // Get validated value
                    $validation = $this->validate_value($field_type, $value);

                    if (!empty($validation)) {
                        add_settings_error($this->id, 'validation_error', $validation, 'error');
                        // Return the old value to prevent saving invalid data
                        return get_option($field_name, '');
                    } else {
                        return $this->sanitize_value($field_type, $value);
                    }
                },
            ]);
        }
    }
}

new CustomOption();
```