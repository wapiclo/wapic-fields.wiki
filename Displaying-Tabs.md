Wapic Fields allows you to organize settings into tabbed sections.  
The example below shows how to create three tabs: **General**, **Conditional**, and **Advanced**.

---

## Example Code

```php
// Start the main settings panel
Wapic_Fields\Field::start_controls_panel(
    array(
        'title' => esc_html__('Wapic Fields Options Example', 'wapic-field'),
        'id'    => $this->id,
        'type'  => 'setting',
    )
);

// Start the Tabs Section
Wapic_Fields\Field::start_controls_section(
    array(
        'general'     => esc_html__('General', 'wapic-field'),
        'conditional' => esc_html__('Conditional', 'wapic-field'),
        'advanced'    => esc_html__('Advanced', 'wapic-field'),
    )
);

/* -------------------------
 * General Tab
 * ------------------------- */
Wapic_Fields\Field::start_controls_group(array('id' => 'general'));
// Add your custom fields here
Wapic_Fields\Field::end_controls_group();

/* -------------------------
 * Conditional Tab
 * ------------------------- */
Wapic_Fields\Field::start_controls_group(array('id' => 'conditional'));
// Add your custom fields here
Wapic_Fields\Field::end_controls_group();

/* -------------------------
 * Advanced Tab
 * ------------------------- */
Wapic_Fields\Field::start_controls_group(array('id' => 'advanced'));
// Add your custom fields here
Wapic_Fields\Field::end_controls_group();

// End Tabs Section
Wapic_Fields\Field::end_controls_section();

// End the panel
Wapic_Fields\Field::end_controls_panel(
    array('type' => 'setting')
);
```

## How It Works
`start_controls_panel()`

Creates the wrapper for the settings panel.

`start_controls_section()`

Defines the available tabs.

`start_controls_group()`

Groups fields inside each tab.

`end_controls_section()`

Closes the tab section.

`end_controls_panel()`

Closes the entire panel.