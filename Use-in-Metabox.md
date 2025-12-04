This guide demonstrates how to create custom meta boxes with Wapic Fields for WordPress posts and custom post types.

## Complete Example

Below is a complete example showing how to register a metabox with custom fields, including validation, sanitization, and error handling.

```php
<?php
/**
 * Example Meta Box using Wapic Fields
 *
 * This file demonstrates how to create a custom meta box
 * with various field types using the Wapic Fields library.
 *
 * @package Wapic_Fields
 */

namespace Wapic_Fields\Example;

if ( ! defined( 'ABSPATH' ) ) {
    exit;
}

use Wapic_Fields\Field;

class Example_Meta {

    /**
     * Metabox ID
     *
     * @var string
     */
    private $id = 'wapic-fields-metabox';

    /**
     * Constructor - Register hooks
     */
    public function __construct() {
        add_action( 'add_meta_boxes', array( $this, 'register' ) );
        add_action( 'save_post', array( $this, 'save' ) );
        add_action( 'admin_notices', array( $this, 'notices' ) );
    }

    /**
     * Display admin notices for validation errors
     *
     * Shows validation messages when saving fails.
     */
    public function notices() {

        $current_screen = get_current_screen();

        // Only show on post edit screens
        if ( $current_screen->base !== 'post' && $current_screen->base !== 'edit' ) {
            return;
        }

        $messages = get_transient( "{$this->id}_metabox_messages" );

        if ( $messages && is_array( $messages ) ) {
            echo '<div class="notice notice-error is-dismissible">';
            foreach ( $messages as $message ) {
                echo '<p>' . esc_html( $message ) . '</p>';
            }
            echo '</div>';
            delete_transient( "{$this->id}_metabox_messages" );
        }
    }

    /**
     * Register the metabox
     *
     * You can change 'post' to any post type like 'page', 'product', etc.
     */
    public function register() {
        add_meta_box(
            $this->id,
            esc_html__( 'Wapic Fields Example', 'wapic-fields' ),
            array( $this, 'render' ),
            'post',      // Post type (change to 'page', 'product', etc.)
            'normal',    // Context: 'normal', 'side', 'advanced'
            'default'    // Priority: 'high', 'default', 'low'
        );
    }

    /**
     * Render the metabox content and fields
     *
     * @param WP_Post $post The current post object.
     */
    public function render( $post ) {

        // Add nonce for security
        wp_nonce_field( "{$this->id}_metabox_save", "{$this->id}_metabox_nonce" );

        // Start the controls panel
        Field::start_controls_panel(
            array(
                'title' => esc_html__( 'Wapic Fields Example', 'wapic-fields' ),
                'id'    => $this->id,
                'type'  => 'metabox',
            )
        );

        // Text field
        Field::add_control(
            array(
                'id'    => '_sample_text',
                'type'  => 'text',
                'label' => esc_html__( 'Text Field', 'wapic-fields' ),
                'value' => get_post_meta( $post->ID, '_sample_text', true ),
            )
        );

        // Email field
        Field::add_control(
            array(
                'id'    => '_sample_email',
                'type'  => 'email',
                'label' => esc_html__( 'Email Address', 'wapic-fields' ),
                'value' => get_post_meta( $post->ID, '_sample_email', true ),
            )
        );

        // Number field
        Field::add_control(
            array(
                'id'    => '_sample_number',
                'type'  => 'number',
                'label' => esc_html__( 'Number', 'wapic-fields' ),
                'value' => get_post_meta( $post->ID, '_sample_number', true ),
            )
        );

        // End the controls panel
        Field::end_controls_panel( array( 'type' => 'metabox' ) );
    }

    /**
     * Save meta box fields with sanitization and validation
     *
     * @param int $post_id The post ID.
     */
    public function save( $post_id ) {

        // Don't save during autosave
        if ( defined( 'DOING_AUTOSAVE' ) && DOING_AUTOSAVE ) {
            return;
        }

        // Check user permissions
        if ( ! current_user_can( 'edit_post', $post_id ) ) {
            return;
        }

        // Verify nonce
        if (
            ! isset( $_POST["{$this->id}_metabox_nonce"] ) ||
            ! wp_verify_nonce( $_POST["{$this->id}_metabox_nonce"], "{$this->id}_metabox_save" )
        ) {
            return;
        }

        // Define fields and their types
        $fields = array(
            '_sample_text'   => 'text',
            '_sample_email'  => 'email',
            '_sample_number' => 'number',
        );

        $error_messages = array();

        // Process each field
        foreach ( $fields as $key => $type ) {

            if ( isset( $_POST[ $key ] ) ) {

                $value      = $_POST[ $key ];
                $validation = Field::validate_value( $type, $value );

                if ( ! empty( $validation ) ) {
                    // Validation failed
                    $error_messages[] = $validation;
                } else {
                    // Validation passed - sanitize and save
                    $sanitized = Field::sanitize_value( $type, $value );
                    update_post_meta( $post_id, $key, $sanitized );
                }
            } elseif ( $type === 'toggle' ) {
                // Toggle fields default to 'no' when not set
                update_post_meta( $post_id, $key, 'no' );
            } elseif ( $type === 'checkbox' ) {
                // Checkbox fields default to empty array when not set
                update_post_meta( $post_id, $key, array() );
            } else {
                // Delete meta if field is not set
                delete_post_meta( $post_id, $key );
            }
        }

        // Store error messages in transient to display on next page load
        if ( ! empty( $error_messages ) ) {
            set_transient( "{$this->id}_metabox_messages", $error_messages, 30 );
        }
    }
}

// Initialize the meta box
new Example_Meta();
```

## Retrieving Saved Values

To display or retrieve the saved field values in your theme or plugin, use the standard WordPress `get_post_meta()` function:

```php
<?php
// Inside The Loop
$sample_text   = get_post_meta( get_the_ID(), '_sample_text', true );
$sample_email  = get_post_meta( get_the_ID(), '_sample_email', true );
$sample_number = get_post_meta( get_the_ID(), '_sample_number', true );

// Example output
echo '<p>' . esc_html( $sample_text ) . '</p>';
echo '<p>Email: ' . esc_html( $sample_email ) . '</p>';
echo '<p>Number: ' . esc_html( $sample_number ) . '</p>';
```

### Outside The Loop

If you're outside the WordPress loop, you need to specify the post ID:

```php
<?php
$post_id = 123; // Replace with your post ID

$sample_text = get_post_meta( $post_id, '_sample_text', true );
echo '<p>' . esc_html( $sample_text ) . '</p>';
```

## Key Points

1. **Nonce Verification**: Always verify the nonce for security
2. **User Permissions**: Check if the user has permission to edit the post
3. **Autosave**: Skip saving during autosave operations
4. **Validation**: Use `Field::validate_value()` to validate input
5. **Sanitization**: Use `Field::sanitize_value()` to sanitize input before saving
6. **Error Handling**: Use transients to display validation errors to users

## Customization

### Change Post Type

To use the metabox with a different post type, change the fourth parameter in `add_meta_box()`:

```php
add_meta_box(
    $this->id,
    esc_html__( 'Wapic Fields Example', 'wapic-fields' ),
    array( $this, 'render' ),
    'page',  // Change to 'page', 'product', 'custom_post_type', etc.
    'normal',
    'default'
);
```

### Change Metabox Position

Modify the fifth parameter to change the metabox position:

- `'normal'` - Below the editor
- `'side'` - In the sidebar
- `'advanced'` - Below normal metaboxes

### Change Priority

Modify the sixth parameter to change the display priority:

- `'high'` - Display at the top
- `'default'` - Normal priority
- `'low'` - Display at the bottom

## Next Steps

- Learn about [Field Types](https://github.com/wapiclo/wapic-fields/wiki/Field-Types)
- Learn about [Conditional Fields](https://github.com/wapiclo/wapic-fields/wiki/Conditional)
- Learn about [Using Tabs](https://github.com/wapiclo/wapic-fields/wiki/Displaying-Tabs)