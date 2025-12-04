Wapic Fields allows you to organize settings into **tabbed sections** for better user experience and organization.  
This guide shows how to create tabbed interfaces in your options pages or metaboxes.

## Basic Example

Below is an example showing how to create three tabs: **General**, **Conditional**, and **Advanced**.

```php
<?php
// Start the main settings panel
Wapic_Fields\Field::start_controls_panel(
    array(
        'title' => esc_html__( 'Wapic Fields Options Example', 'wapic-field' ),
        'id'    => $this->id,
        'type'  => 'setting',
    )
);

// Define the tabs
Wapic_Fields\Field::start_controls_section(
    array(
        'general'     => esc_html__( 'General', 'wapic-field' ),
        'conditional' => esc_html__( 'Conditional', 'wapic-field' ),
        'advanced'    => esc_html__( 'Advanced', 'wapic-field' ),
    )
);

/* -------------------------
 * General Tab
 * ------------------------- */
Wapic_Fields\Field::start_controls_group( array( 'id' => 'general' ) );

// Add your fields here
Wapic_Fields\Field::add_control(
    array(
        'id'    => '_general_setting',
        'type'  => 'text',
        'label' => esc_html__( 'General Setting', 'wapic-field' ),
        'value' => get_option( '_general_setting' ),
    )
);

Wapic_Fields\Field::end_controls_group();

/* -------------------------
 * Conditional Tab
 * ------------------------- */
Wapic_Fields\Field::start_controls_group( array( 'id' => 'conditional' ) );

// Add your fields here
Wapic_Fields\Field::add_control(
    array(
        'id'    => '_conditional_setting',
        'type'  => 'toggle',
        'label' => esc_html__( 'Conditional Setting', 'wapic-field' ),
        'value' => get_option( '_conditional_setting' ),
    )
);

Wapic_Fields\Field::end_controls_group();

/* -------------------------
 * Advanced Tab
 * ------------------------- */
Wapic_Fields\Field::start_controls_group( array( 'id' => 'advanced' ) );

// Add your fields here
Wapic_Fields\Field::add_control(
    array(
        'id'    => '_advanced_setting',
        'type'  => 'textarea',
        'label' => esc_html__( 'Advanced Setting', 'wapic-field' ),
        'value' => get_option( '_advanced_setting' ),
    )
);

Wapic_Fields\Field::end_controls_group();

// End the tabs section
Wapic_Fields\Field::end_controls_section();

// End the panel
Wapic_Fields\Field::end_controls_panel(
    array( 'type' => 'setting' )
);
```

## How It Works

### 1. `start_controls_panel()`

Creates the wrapper for the entire settings panel.

**Parameters:**
- `title` - The page title
- `id` - Unique identifier for the panel
- `type` - Panel type: `'setting'` for options pages, `'metabox'` for metaboxes

### 2. `start_controls_section()`

Defines the available tabs as an associative array.

**Format:**
```php
array(
    'tab_id_1' => 'Tab Label 1',
    'tab_id_2' => 'Tab Label 2',
    'tab_id_3' => 'Tab Label 3',
)
```

### 3. `start_controls_group()`

Groups fields inside each tab. The `id` must match one of the tab IDs defined in `start_controls_section()`.

**Parameters:**
- `id` - Must match a tab ID from the section

### 4. `end_controls_group()`

Closes the current tab group.

### 5. `end_controls_section()`

Closes the tabs section.

### 6. `end_controls_panel()`

Closes the entire panel.

**Parameters:**
- `type` - Must match the type used in `start_controls_panel()`

## Complete Options Page Example

Here's a complete example of an options page with tabs:

```php
<?php
namespace Wapic_Fields\Example;

use Wapic_Fields\Field;

class Example_Options_With_Tabs {

    private $id = 'wapic-options-tabs';

    public function __construct() {
        add_action( 'admin_menu', array( $this, 'register' ) );
        add_action( 'admin_init', array( $this, 'save' ) );
    }

    public function register() {
        add_menu_page(
            esc_html__( 'Settings with Tabs', 'wapic-field' ),
            esc_html__( 'Settings', 'wapic-field' ),
            'manage_options',
            $this->id,
            array( $this, 'render' ),
            'dashicons-admin-settings',
            9999
        );
    }

    public function render() {

        // Start panel
        Field::start_controls_panel(
            array(
                'title' => esc_html__( 'Settings with Tabs', 'wapic-field' ),
                'id'    => $this->id,
                'type'  => 'setting',
            )
        );

        // Define tabs
        Field::start_controls_section(
            array(
                'general'  => esc_html__( 'General Settings', 'wapic-field' ),
                'display'  => esc_html__( 'Display Options', 'wapic-field' ),
                'advanced' => esc_html__( 'Advanced', 'wapic-field' ),
            )
        );

        // General Tab
        Field::start_controls_group( array( 'id' => 'general' ) );
        
        Field::add_control(
            array(
                'id'    => '_site_title',
                'type'  => 'text',
                'label' => esc_html__( 'Site Title', 'wapic-field' ),
                'value' => get_option( '_site_title' ),
            )
        );

        Field::add_control(
            array(
                'id'    => '_site_description',
                'type'  => 'textarea',
                'label' => esc_html__( 'Site Description', 'wapic-field' ),
                'value' => get_option( '_site_description' ),
            )
        );

        Field::end_controls_group();

        // Display Tab
        Field::start_controls_group( array( 'id' => 'display' ) );

        Field::add_control(
            array(
                'id'    => '_primary_color',
                'type'  => 'color',
                'label' => esc_html__( 'Primary Color', 'wapic-field' ),
                'value' => get_option( '_primary_color' ),
            )
        );

        Field::add_control(
            array(
                'id'    => '_logo',
                'type'  => 'image',
                'label' => esc_html__( 'Logo', 'wapic-field' ),
                'value' => get_option( '_logo' ),
            )
        );

        Field::end_controls_group();

        // Advanced Tab
        Field::start_controls_group( array( 'id' => 'advanced' ) );

        Field::add_control(
            array(
                'id'    => '_custom_css',
                'type'  => 'textarea',
                'label' => esc_html__( 'Custom CSS', 'wapic-field' ),
                'value' => get_option( '_custom_css' ),
            )
        );

        Field::add_control(
            array(
                'id'    => '_custom_js',
                'type'  => 'textarea',
                'label' => esc_html__( 'Custom JavaScript', 'wapic-field' ),
                'value' => get_option( '_custom_js' ),
            )
        );

        Field::end_controls_group();

        // End tabs and panel
        Field::end_controls_section();
        Field::end_controls_panel( array( 'type' => 'setting' ) );
    }

    public function save() {
        // Register your settings here
        // See the Options Setting documentation for details
    }
}

new Example_Options_With_Tabs();
```

## Using Tabs in Metaboxes

Tabs also work in metaboxes. Simply change the `type` parameter to `'metabox'`:

```php
<?php
// In your metabox render method
Field::start_controls_panel(
    array(
        'title' => esc_html__( 'Post Settings', 'wapic-field' ),
        'id'    => $this->id,
        'type'  => 'metabox', // Changed from 'setting'
    )
);

Field::start_controls_section(
    array(
        'content' => esc_html__( 'Content', 'wapic-field' ),
        'seo'     => esc_html__( 'SEO', 'wapic-field' ),
    )
);

// Content Tab
Field::start_controls_group( array( 'id' => 'content' ) );
// Add fields...
Field::end_controls_group();

// SEO Tab
Field::start_controls_group( array( 'id' => 'seo' ) );
// Add fields...
Field::end_controls_group();

Field::end_controls_section();
Field::end_controls_panel( array( 'type' => 'metabox' ) );
```

## Combining Tabs with Conditional Fields

You can use conditional fields within tabs:

```php
<?php
Field::start_controls_group( array( 'id' => 'display' ) );

// Toggle field
Field::add_control(
    array(
        'id'    => '_enable_custom_logo',
        'type'  => 'toggle',
        'label' => esc_html__( 'Enable Custom Logo', 'wapic-field' ),
        'value' => get_option( '_enable_custom_logo' ),
    )
);

// Conditional field - only shows when toggle is 'yes'
Field::add_control(
    array(
        'id'        => '_custom_logo',
        'type'      => 'image',
        'label'     => esc_html__( 'Custom Logo', 'wapic-field' ),
        'value'     => get_option( '_custom_logo' ),
        'condition' => array(
            'field' => '_enable_custom_logo',
            'value' => 'yes',
        ),
    )
);

Field::end_controls_group();
```

## Best Practices

1. **Logical Grouping**: Group related fields together in the same tab
2. **Clear Labels**: Use descriptive tab labels that clearly indicate the content
3. **Tab Order**: Place the most commonly used settings in the first tab
4. **Not Too Many**: Limit to 3-5 tabs for better usability
5. **Consistent Naming**: Use consistent naming conventions for tab IDs

## Next Steps

- Learn about [Field Types](https://github.com/wapiclo/wapic-fields/wiki/Field-Types)
- Learn about [Conditional Fields](https://github.com/wapiclo/wapic-fields/wiki/Conditional)
- Learn about [Use in Options](https://github.com/wapiclo/wapic-fields/wiki/Use-in-Options-Setting)
- Learn about [Use in Metabox](https://github.com/wapiclo/wapic-fields/wiki/Use-in-Metabox)