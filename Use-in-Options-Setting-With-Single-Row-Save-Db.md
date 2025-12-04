## Options Page Single Row Example

Stores all plugin settings inside a single WordPress option row. This improves performance by reducing database queries, keeps the database clean, and makes the settings easier to manage, cache, export, and remove.

## Why Store Settings in a Single Option Row?

* Saving all settings in one option (as an array) provides several benefits:
* Fewer database queries — only one query to load all settings.
* Better performance — values are automatically cached by WordPress.
* Cleaner database — prevents option bloat and simplifies uninstall.
* Easier maintenance — add or remove fields without creating new options.
* Simpler export/import — all data is stored in a single structured array.

## Register Custom Fields on a Options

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
### Displaying Values With Custom Function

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
