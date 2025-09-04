# Wapic Fields – Conditional Fields Example

Wapic Fields allows you to **show or hide fields dynamically** based on the value of another field.  
This feature is useful for adding **conditional logic** in metaboxes, option pages, or term meta fields.

---

## Example: Toggle and URL Conditional

In this example, the **URL field** will only appear if the **Toggle field** is set to `yes`.

```php
// 1. Toggle field
$this->add_control([
    'id'    => '_sample_toggle_conditional',
    'type'  => 'toggle',
    'label' => 'Toggle Conditional',
    'value' => 'yes', // initial value
]);

// 2. URL field that appears conditionally
$this->add_control([
    'id'          => '_sample_url_conditional',
    'type'        => 'url',
    'label'       => 'URL Conditional',
    'description' => 'This URL field is required when the toggle is enabled (value = "yes")',
    'value'       => 'https://example.com',
    'condition'   => [
        'field' => '_sample_toggle_conditional', // the controlling field
        'value' => 'yes',                        // show this field only if toggle = "yes"
    ],
]);
