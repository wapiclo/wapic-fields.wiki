This guide demonstrates how to add custom fields to WordPress taxonomies (categories, tags, and custom taxonomies) using Wapic Fields.

## Complete Example

Below is a complete example showing how to add custom fields to the Category taxonomy, including validation, sanitization, and error handling.

```php
<?php
/**
 * Example Taxonomy Fields using Wapic Fields
 *
 * This demonstrates how to add custom fields to taxonomy terms
 * (Category) with validation, sanitization, and error notices.
 *
 * @package Wapic_Fields
 */

namespace Wapic_Fields\Example;

if ( ! defined( 'ABSPATH' ) ) {
    exit;
}

use Wapic_Fields\Field;

class Example_Taxonomy {

    /**
     * Taxonomy slug
     *
     * @var string
     */
    private $id = 'category';

    /**
     * Constructor - Register hooks
     */
    public function __construct() {

        // Display fields on add and edit screens
        add_action( 'category_add_form_fields', array( $this, 'add_field' ) );
        add_action( 'category_edit_form_fields', array( $this, 'edit_field' ) );

        // Save fields when term is created or edited
        add_action( 'created_category', array( $this, 'save_field' ), 10, 2 );
        add_action( 'edited_category', array( $this, 'save_field' ), 10, 2 );

        // Display validation error notices
        add_action( 'admin_notices', array( $this, 'notices' ) );
    }

    /**
     * Display admin notices for validation errors
     */
    public function notices() {

        // Only show on this taxonomy's admin pages
        if ( ! isset( $_GET['taxonomy'] ) || $_GET['taxonomy'] !== $this->id ) {
            return;
        }

        $messages = get_transient( "{$this->id}_taxonomy_messages" );

        if ( ! $messages || ! is_array( $messages ) ) {
            return;
        }

        echo '<div class="notice notice-error is-dismissible">';
        foreach ( $messages as $message ) {
            echo '<p>' . esc_html( $message ) . '</p>';
        }
        echo '</div>';

        delete_transient( "{$this->id}_taxonomy_messages" );
    }

    /**
     * Add term screen (Add New Category)
     *
     * @param string $taxonomy The taxonomy slug.
     */
    public function add_field( $taxonomy ) {
        $this->render_fields();
    }

    /**
     * Edit term screen (Edit Category)
     *
     * @param WP_Term $term The term object.
     */
    public function edit_field( $term ) {
        $this->render_fields( $term->term_id );
    }

    /**
     * Render all form fields for taxonomy
     *
     * Reusable for both Add and Edit screens.
     *
     * @param int $term_id The term ID (0 for new terms).
     */
    private function render_fields( $term_id = 0 ) {

        // Text field
        Field::add_control(
            array(
                'id'    => '_sample_text',
                'type'  => 'text',
                'label' => esc_html__( 'Text Field', 'wapic-fields' ),
                'value' => $term_id ? get_term_meta( $term_id, '_sample_text', true ) : '',
            )
        );

        // Email field
        Field::add_control(
            array(
                'id'    => '_sample_email',
                'type'  => 'email',
                'label' => esc_html__( 'Email Address', 'wapic-fields' ),
                'value' => $term_id ? get_term_meta( $term_id, '_sample_email', true ) : '',
            )
        );

        // Number field
        Field::add_control(
            array(
                'id'    => '_sample_number',
                'type'  => 'number',
                'label' => esc_html__( 'Number', 'wapic-fields' ),
                'value' => $term_id ? get_term_meta( $term_id, '_sample_number', true ) : '',
            )
        );
    }

    /**
     * Save custom taxonomy fields
     *
     * @param int $term_id The term ID.
     * @param int $tt_id   The term taxonomy ID.
     */
    public function save_field( $term_id, $tt_id ) {

        // Define all fields and their types
        $fields = array(
            '_sample_text'   => 'text',
            '_sample_email'  => 'email',
            '_sample_number' => 'number',
        );

        $errors = array();

        // Process each field
        foreach ( $fields as $key => $type ) {

            // Field exists in POST - validate and save
            if ( isset( $_POST[ $key ] ) ) {

                $value      = $_POST[ $key ];
                $validation = Field::validate_value( $type, $value );

                if ( ! empty( $validation ) ) {
                    // Validation failed
                    $errors[] = $validation;
                } else {
                    // Validation passed - sanitize and save
                    $sanitized = Field::sanitize_value( $type, $value );
                    update_term_meta( $term_id, $key, $sanitized );
                }
            } else {
                // Field not in POST - delete meta
                delete_term_meta( $term_id, $key );
            }
        }

        // Store errors in transient to display on next page load
        if ( ! empty( $errors ) ) {
            set_transient( "{$this->id}_taxonomy_messages", $errors, 30 );
        }
    }
}

// Initialize the taxonomy fields
new Example_Taxonomy();
```

## Retrieving Saved Values

To display or retrieve the saved taxonomy field values, use the standard WordPress `get_term_meta()` function:

```php
<?php
// Get the current term ID
$term_id = get_queried_object_id(); // On taxonomy archive pages

// Or get a specific term ID
$term_id = 123; // Replace with your term ID

// Retrieve values
$sample_text   = get_term_meta( $term_id, '_sample_text', true );
$sample_email  = get_term_meta( $term_id, '_sample_email', true );
$sample_number = get_term_meta( $term_id, '_sample_number', true );

// Example output
echo '<p>' . esc_html( $sample_text ) . '</p>';
echo '<p>Email: <a href="mailto:' . esc_attr( $sample_email ) . '">' . esc_html( $sample_email ) . '</a></p>';
echo '<p>Number: ' . esc_html( $sample_number ) . '</p>';
```

### In Taxonomy Archive Template

```php
<?php
// In category.php, tag.php, or taxonomy.php
if ( is_category() || is_tag() || is_tax() ) {
    $term_id = get_queried_object_id();
    $sample_text = get_term_meta( $term_id, '_sample_text', true );
    
    if ( $sample_text ) {
        echo '<p>' . esc_html( $sample_text ) . '</p>';
    }
}
```

### In The Loop

```php
<?php
// Get term meta for the first category of the current post
$categories = get_the_category();
if ( ! empty( $categories ) ) {
    $term_id = $categories[0]->term_id;
    $sample_text = get_term_meta( $term_id, '_sample_text', true );
    echo '<p>' . esc_html( $sample_text ) . '</p>';
}
```

## Using with Custom Taxonomies

To use these fields with a custom taxonomy, change the taxonomy slug in the hooks:

```php
private $id = 'product_category'; // Your custom taxonomy slug

public function __construct() {
    // Replace 'category' with your taxonomy slug
    add_action( 'product_category_add_form_fields', array( $this, 'add_field' ) );
    add_action( 'product_category_edit_form_fields', array( $this, 'edit_field' ) );
    add_action( 'created_product_category', array( $this, 'save_field' ), 10, 2 );
    add_action( 'edited_product_category', array( $this, 'save_field' ), 10, 2 );
    add_action( 'admin_notices', array( $this, 'notices' ) );
}
```

## Using with Multiple Taxonomies

To use the same fields across multiple taxonomies:

```php
public function __construct() {
    $taxonomies = array( 'category', 'post_tag', 'product_category' );
    
    foreach ( $taxonomies as $taxonomy ) {
        add_action( "{$taxonomy}_add_form_fields", array( $this, 'add_field' ) );
        add_action( "{$taxonomy}_edit_form_fields", array( $this, 'edit_field' ) );
        add_action( "created_{$taxonomy}", array( $this, 'save_field' ), 10, 2 );
        add_action( "edited_{$taxonomy}", array( $this, 'save_field' ), 10, 2 );
    }
    
    add_action( 'admin_notices', array( $this, 'notices' ) );
}
```

## Key Points

1. **Two Screens**: Taxonomy fields appear on both "Add New" and "Edit" screens
2. **Reusable Rendering**: Use a single `render_fields()` method for both screens
3. **Validation**: Use `Field::validate_value()` to validate input
4. **Sanitization**: Use `Field::sanitize_value()` to sanitize input before saving
5. **Error Handling**: Use transients to display validation errors
6. **Deletion**: Delete meta when field is empty or not submitted

## Common Taxonomies

Here are the default WordPress taxonomies you can use:

| Taxonomy | Slug | Description |
|----------|------|-------------|
| Category | `category` | Post categories |
| Tag | `post_tag` | Post tags |
| Link Category | `link_category` | Link categories (if enabled) |

For WooCommerce:
- Product Category: `product_cat`
- Product Tag: `product_tag`

## Next Steps

- Learn about [Field Types](https://github.com/wapiclo/wapic-fields/wiki/Field-Types)
- Learn about [Conditional Fields](https://github.com/wapiclo/wapic-fields/wiki/Conditional)
- Learn about [Use in Metabox](https://github.com/wapiclo/wapic-fields/wiki/Use-in-Metabox)
- Learn about [Use in Options](https://github.com/wapiclo/wapic-fields/wiki/Use-in-Options-Setting)