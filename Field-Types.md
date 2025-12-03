Wapic Fields includes a wide range of field types for handling different data inputs in WordPress.  
Each field supports a shared set of attributes as shown below.

---
## Common Field Attributes

| Attribute  | Description                                                       |
| ---------- | ----------------------------------------------------------------- |
| `id`       | (string) Unique field key. **Required**                           |
| `type`     | (string) Type of field (see list below). **Required**             |
| `label`    | (string) Label shown in the admin interface.                      |
| `value`    | (mixed) Default or stored value (metabox, option, and term meta). |
| `required` | (bool) Whether the field is required. Default `false`.            |
| `choices`  | (array) Used for select, select2, radio, checkbox group.          |
| `desc`     | (string) Description/help text.                                   |

## Initializing Fields

### 1. Using a Custom Class

If you are building fields within your own class, import the Field class:

```php
use Wapic_Fields\Field;

class CustomField{
    // Use Field::add_control() to define fields
}
```

### 2. Using the Field Class Directly

You can also register fields without creating or extending a class by calling the `Field` class directly:

```php
Wapic_Fields\Field::add_control([
   // field definition here
]);
```

## Available Field Types

Below are all the field types supported by Wapic Fields.

### 1. Text

```php
Wapic_Fields\Field::add_control([
  'id'    => 'example_text',
  'type'  => 'text',
  'label' => 'Text',
  'value' => 'Sample string',
])
```

### 2. Textarea

```php
Wapic_Fields\Field::add_control([
  'id'    => 'example_textarea',
  'type'  => 'textarea',
  'label' => 'Text Area',
  'value' => 'Sample string',
])
```

### 3. URL

```php
Wapic_Fields\Field::add_control([
  'id'    => 'example_url',
  'type'  => 'url',
  'label' => 'URL',
  'value' => 'https://example.com',
])
```

### 4. Email

```php
Wapic_Fields\Field::add_control([
  'id'    => 'example_email',
  'type'  => 'text',
  'label' => 'Email',
  'value' => 'email@example.com',
])
```

### 5. Number

```php
Wapic_Fields\Field::add_control([
  'id'    => 'example_number',
  'type'  => 'number',
  'label' => 'Number',
  'value' => '123456789',
])
```

### 6. Phone

```php
Wapic_Fields\Field::add_control([
  'id'    => 'example_phone',
  'type'  => 'phone',
  'label' => 'Phone',
  'value' => '123456789',
])
```

### 7. Checkbox

```php
Wapic_Fields\Field::add_control([
  'id'    => 'example_checkbox',
  'type'  => 'checkbox',
  'label' => 'Checkbox',
  'options'  => [
         'option_1' => 'Option 1',
         'option_2' => 'Option 2',
         'option_3' => 'Option 3',
   ],
  'value' => 'option_1',
])
```

### 8. Radio

```php
Wapic_Fields\Field::add_control([
  'id'    => 'example_radio',
  'type'  => 'radio',
  'label' => 'Radio',
  'options' => [
        'option_1' => 'Option 1',
        'option_2' => 'Option 2',
        'option_3' => 'Option 3',
    ],
  'value' => 'option_1',
])
```

### 9. Toggle

```php
Wapic_Fields\Field::add_control([
  'id'    => 'example_toggle',
  'type'  => 'toggle',
  'label' => 'Toggle',
  'value' => 'yes', // yes or no
])
```

### 10. Select

```php
Wapic_Fields\Field::add_control([
  'id'    => 'example_select',
  'type'  => 'select',
  'label' => 'Select',
  'options' => [
        'option_1' => 'Option 1',
        'option_2' => 'Option 2',
        'option_3' => 'Option 3',
    ],
  'value' => 'option_1',
])
```

### 11. Select2

```php
Wapic_Fields\Field::add_control([
  'id'    => 'example_select2',
  'type'  => 'select2',
  'label' => 'Select2',
  'options' => [
        'option_1' => 'Option 1',
        'option_2' => 'Option 2',
        'option_3' => 'Option 3',
    ],
  'value' => 'option_1,option_2',
  'attributes' => [
       'multiple' => true,
       'placeholder' => 'Select options...',
       'allow_clear' => true,
 ]
])
```

### 12. Image

```php
Wapic_Fields\Field::add_control([
  'id'    => 'example_image',
  'type'  => 'image',
  'label' => 'Image',
  'value' => 123, // attachment ID
])
```

### 13. Gallery

```php
Wapic_Fields\Field::add_control([
  'id'    => 'example_gallery',
  'type'  => 'gallery',
  'label' => 'Gallery',
  'value' => '123,124,125', // attachment IDs separated by comma
])
```

### 14. File

```php
Wapic_Fields\Field::add_control([
  'id'    => 'example_file',
  'type'  => 'file',
  'label' => 'File',
  'value' => 'https://example.com/file.pdf', // URL
])
```

### 15. Color

```php
Wapic_Fields\Field::add_control([
  'id'    => 'example_color',
  'type'  => 'color',
  'label' => 'Color',
  'value' => '#000000',
])
```

### 16. Date

```php
Wapic_Fields\Field::add_control([
  'id'    => 'example_date',
  'type'  => 'date',
  'label' => 'Date',
  'value' => '2025-09-04',
])
```

### 17. WP Editor

```php
Wapic_Fields\Field::add_control([
  'id'    => 'example_wp_editor',
  'type'  => 'wp_editor',
  'label' => 'WP Editor',
  'value' => '<p>HTML content here</p>',
])
```
