# Field Types

Wapic Fields includes a wide range of field types for handling different data inputs in WordPress.  
Each field supports a shared set of attributes as shown below.

## Common Field Attributes

All field types support these common attributes:

| Attribute | Type | Description | Required |
| --- | --- | --- | --- |
| `id` | string | Unique field identifier/key | Yes |
| `type` | string | Type of field (see list below) | Yes |
| `label` | string | Label displayed in the admin interface | No |
| `value` | mixed | Default or stored value (for metabox, option, and term meta) | No |
| `required` | boolean | Whether the field is required. Default: `false` | No |
| `choices` | array | Options for select, select2, radio, and checkbox fields | No |
| `desc` | string | Description or help text displayed below the field | No |
| `condition` | array | Conditional logic to show/hide field based on another field | No |
| `attributes` | array | Additional HTML attributes for the field | No |

## Initializing Fields

There are two ways to initialize fields in Wapic Fields:

### Method 1: Using a Custom Class

If you're building fields within your own class, import the Field class:

```php
use Wapic_Fields\Field;

class CustomField {
    public function __construct() {
        Field::add_control([
            'id'    => 'my_field',
            'type'  => 'text',
            'label' => 'My Field',
        ]);
    }
}
```

### Method 2: Using the Field Class Directly

You can also register fields without creating a class by calling the `Field` class directly:

```php
Wapic_Fields\Field::add_control([
    'id'    => 'my_field',
    'type'  => 'text',
    'label' => 'My Field',
]);
```

## Available Field Types

Below are all the field types supported by Wapic Fields with usage examples.

### 1. Text

Single-line text input field.

```php
Wapic_Fields\Field::add_control([
    'id'    => 'example_text',
    'type'  => 'text',
    'label' => 'Text Field',
    'value' => 'Sample text',
]);
```

### 2. Textarea

Multi-line text input field.

```php
Wapic_Fields\Field::add_control([
    'id'    => 'example_textarea',
    'type'  => 'textarea',
    'label' => 'Textarea Field',
    'value' => 'Sample multi-line text',
]);
```

### 3. URL

URL input field with built-in validation.

```php
Wapic_Fields\Field::add_control([
    'id'    => 'example_url',
    'type'  => 'url',
    'label' => 'URL Field',
    'value' => 'https://example.com',
]);
```

### 4. Email

Email input field with built-in validation.

```php
Wapic_Fields\Field::add_control([
    'id'    => 'example_email',
    'type'  => 'email',
    'label' => 'Email Field',
    'value' => 'email@example.com',
]);
```

### 5. Number

Numeric input field.

```php
Wapic_Fields\Field::add_control([
    'id'    => 'example_number',
    'type'  => 'number',
    'label' => 'Number Field',
    'value' => '123',
]);
```

### 6. Phone

Phone number input field.

```php
Wapic_Fields\Field::add_control([
    'id'    => 'example_phone',
    'type'  => 'phone',
    'label' => 'Phone Field',
    'value' => '+1234567890',
]);
```

### 7. Checkbox

Checkbox field for multiple selections.

```php
Wapic_Fields\Field::add_control([
    'id'      => 'example_checkbox',
    'type'    => 'checkbox',
    'label'   => 'Checkbox Field',
    'options' => [
        'option_1' => 'Option 1',
        'option_2' => 'Option 2',
        'option_3' => 'Option 3',
    ],
    'value'   => ['option_1', 'option_2'],
]);
```

### 8. Radio

Radio button field for single selection.

```php
Wapic_Fields\Field::add_control([
    'id'      => 'example_radio',
    'type'    => 'radio',
    'label'   => 'Radio Field',
    'options' => [
        'option_1' => 'Option 1',
        'option_2' => 'Option 2',
        'option_3' => 'Option 3',
    ],
    'value'   => 'option_1',
]);
```

### 9. Toggle

On/off toggle switch.

```php
Wapic_Fields\Field::add_control([
    'id'    => 'example_toggle',
    'type'  => 'toggle',
    'label' => 'Toggle Field',
    'value' => 'yes', // 'yes' or 'no'
]);
```

### 10. Select

Standard dropdown select field.

```php
Wapic_Fields\Field::add_control([
    'id'      => 'example_select',
    'type'    => 'select',
    'label'   => 'Select Field',
    'options' => [
        'option_1' => 'Option 1',
        'option_2' => 'Option 2',
        'option_3' => 'Option 3',
    ],
    'value'   => 'option_1',
]);
```

### 11. Select2

Enhanced select field with search functionality and multiple selection support.

```php
Wapic_Fields\Field::add_control([
    'id'         => 'example_select2',
    'type'       => 'select2',
    'label'      => 'Select2 Field',
    'options'    => [
        'option_1' => 'Option 1',
        'option_2' => 'Option 2',
        'option_3' => 'Option 3',
    ],
    'value'      => 'option_1,option_2',
    'attributes' => [
        'multiple'    => true,
        'placeholder' => 'Select options...',
        'allow_clear' => true,
    ],
]);
```

### 12. Image

Single image upload field using WordPress Media Library.

```php
Wapic_Fields\Field::add_control([
    'id'    => 'example_image',
    'type'  => 'image',
    'label' => 'Image Field',
    'value' => 123, // WordPress attachment ID
]);
```

### 13. Gallery

Multiple image upload field using WordPress Media Library.

```php
Wapic_Fields\Field::add_control([
    'id'    => 'example_gallery',
    'type'  => 'gallery',
    'label' => 'Gallery Field',
    'value' => '123,124,125', // Comma-separated attachment IDs
]);
```

### 14. File

File upload field using WordPress Media Library.

```php
Wapic_Fields\Field::add_control([
    'id'    => 'example_file',
    'type'  => 'file',
    'label' => 'File Field',
    'value' => 'https://example.com/file.pdf',
]);
```

### 15. Color

Color picker field.

```php
Wapic_Fields\Field::add_control([
    'id'    => 'example_color',
    'type'  => 'color',
    'label' => 'Color Field',
    'value' => '#000000',
]);
```

### 16. Date

Date picker field.

```php
Wapic_Fields\Field::add_control([
    'id'    => 'example_date',
    'type'  => 'date',
    'label' => 'Date Field',
    'value' => '2025-09-04', // Format: YYYY-MM-DD
]);
```

### 17. WP Editor

WordPress rich text editor (TinyMCE).

```php
Wapic_Fields\Field::add_control([
    'id'    => 'example_wp_editor',
    'type'  => 'wp_editor',
    'label' => 'WP Editor Field',
    'value' => '<p>HTML content here</p>',
]);
```

### 18. Slider

Used for selecting numeric values by dragging a slider.

```php
Wapic_Fields\Field::add_control([
    'id'          => 'my_slider_field',
    'type'        => 'slider',
    'label'       => 'Select Value',
    'description' => 'Slide to set the numeric value.',
    'value'       => get_option('my_slider_field', 50),
    'attributes'  => [
        'min'  => 0,   // Minimum value
        'max'  => 100, // Maximum value
        'step' => 5,   // Incremental step
    ],
]);
```

### 19. Image Select

Perfect for selecting layouts or design presets visually.

```php
Wapic_Fields\Field::add_control([
    'id'      => 'layout_style',
    'type'    => 'image_select',
    'label'   => 'Select Layout',
    'options' => [
        'grid' => [
            'label' => 'Grid Layout',
            'image' => 'https://path-to-image/grid.png',
        ],
        'list' => [
            'label' => 'List Layout',
            'image' => 'https://path-to-image/list.png',
        ],
    ],
    'value'   => get_option('layout_style', 'grid'),
]);
```

### 20. Code Editor

Provides a professional code editor within the admin interface.

```php
Wapic_Fields\Field::add_control([
    'id'          => 'custom_html',
    'type'        => 'code_editor',
    'label'       => 'Custom HTML',
    'description' => 'Enter your custom HTML code here.',
    'value'       => get_option('custom_html', '<p>Hello World</p>'),
    'attributes'  => [
        'language' => 'text/html', // Options: text/html, text/css, javascript
    ],
]);
```

### 21. Repeater Fields

A repeater lets you create multiple rows of fields from one field definition. Each row uses regular Wapic Fields controls, and the saved value is a nested array.

```php
$features_field = array(
    'id'           => 'features',
    'type'         => 'repeater',
    'label'        => 'Features',
    'row_label'    => '{{title}}',
    'button_label' => 'Add Feature',
    'sortable'     => true,
    'min_rows'     => 0,
    'max_rows'     => 0,
    'default_rows' => 1,
    'fields'       => array(
        array(
            'id'       => 'title',
            'type'     => 'text',
            'label'    => 'Title',
            'required' => true,
        ),
        array(
            'id'    => 'description',
            'type'  => 'textarea',
            'label' => 'Description',
        ),
        array(
            'id'    => 'add_link',
            'type'  => 'toggle',
            'label' => 'Add a link',
        ),
        array(
            'id'        => 'link',
            'type'      => 'url',
            'label'     => 'Link URL',
            'condition' => array(
                'field' => 'add_link',
                'value' => 'yes',
            ),
        ),
    ),
);

Field::add_control(
    array_merge(
        $features_field,
        array(
            'value' => get_option( 'features', array() ),
        )
    )
);
```

## Next Steps

- Learn how to use fields in [Metaboxes](https://github.com/wapiclo/wapic-fields/wiki/Use-in-Metabox)
- Learn how to use fields in [Options Pages](https://github.com/wapiclo/wapic-fields/wiki/Use-in-Options-Setting)
- Learn how to use fields in [Taxonomy Terms](https://github.com/wapiclo/wapic-fields/wiki/Use-in-Taxonomy)
- Learn about [Conditional Fields](https://github.com/wapiclo/wapic-fields/wiki/Conditional)