
Wapic Fields allows you to show or hide fields dynamically based on the value of another field.  
This is useful for creating **conditional logic** in your metaboxes, option pages, or term meta.

---

## Example: Toggle and URL Conditional

```php
// 1. Toggle field
$this->add_control([
    'id'    => '_sample_toggle_conditional',
    'type'  => 'toggle',
    'label' => 'Toggle Conditional',
    'value' => 'yes',
]);

// 2. URL field that appears only if toggle is "yes"
$this->add_control([
    'id'          => '_sample_url_conditional',
    'type'        => 'url',
    'label'       => 'URL Conditional',
    'description' => 'This URL field is required when the toggle is on (value = "yes")',
    'value' => 'https://example.com',
    'condition'   => [
        'field' => '_sample_toggle_conditional', // the field to watch
        'value' => 'yes',                        // show this field when toggle = "yes"
    ],
]);

```