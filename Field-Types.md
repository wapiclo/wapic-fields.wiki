Wapic Fields provides multiple field types to handle different data inputs in WordPress.  
Each field can define the following common attributes:

| Attribute  | Description                                                                 |
|------------|-----------------------------------------------------------------------------|
| `id`       | (string) Unique field key. **Required**                                     |
| `type`     | (string) Type of field (see list below). **Required**                       |
| `label`    | (string) Label shown in the admin interface.                                |
| `value`    | (mixed) Default or stored value (metabox, option, and term meta).                                            |
| `required` | (bool) Whether the field is required. Default `false`.                      |
| `choices`  | (array) Used for select, select2, radio, checkbox group.                             |
| `desc`     | (string) Description/help text.        

## Available Field Types

### 1. Text
```php
$this->add_control([
  'id'    => 'subtitle',
  'type'  => 'text',
  'label' => 'Subtitle',
])
```

### 2. Textarea
```php
$this->add_control([
  'id'    => 'subtitle',
  'type'  => 'text',
  'label' => 'Subtitle',
])
```

### 3. URL

```php
$this->add_control([
  'id'    => 'subtitle',
  'type'  => 'text',
  'label' => 'Subtitle',
])
```

### 4. Email

```php
$this->add_control([
  'id'    => 'subtitle',
  'type'  => 'text',
  'label' => 'Subtitle',
])
```

### 5. Number

```php
$this->add_control([
  'id'    => 'subtitle',
  'type'  => 'text',
  'label' => 'Subtitle',
])
```

### 6. Phone

```php
$this->add_control([
  'id'    => 'subtitle',
  'type'  => 'text',
  'label' => 'Subtitle',
])
```

### 7. Checkbox

```php
$this->add_control([
  'id'    => 'subtitle',
  'type'  => 'text',
  'label' => 'Subtitle',
])
```

### 8. Radio

```php
$this->add_control([
  'id'    => 'subtitle',
  'type'  => 'text',
  'label' => 'Subtitle',
])
```
### 9. Toggle

```php
$this->add_control([
  'id'    => 'subtitle',
  'type'  => 'text',
  'label' => 'Subtitle',
])
```

### 10. Select
```php
$this->add_control([
  'id'    => 'subtitle',
  'type'  => 'text',
  'label' => 'Subtitle',
])
```

### 11. Select2

```php
$this->add_control([
  'id'    => 'subtitle',
  'type'  => 'text',
  'label' => 'Subtitle',
])
```

### 12. Image

```php
$this->add_control([
  'id'    => 'subtitle',
  'type'  => 'text',
  'label' => 'Subtitle',
])
```

### 13. Gallery (Upload multiple images)

```php
$this->add_control([
  'id'    => 'subtitle',
  'type'  => 'text',
  'label' => 'Subtitle',
])
```

### 14. File

```php
$this->add_control([
  'id'    => 'subtitle',
  'type'  => 'text',
  'label' => 'Subtitle',
])
```

### 15. Color

```php
$this->add_control([
  'id'    => 'subtitle',
  'type'  => 'text',
  'label' => 'Subtitle',
])
```

### 16. Date

```php
$this->add_control([
  'id'    => 'subtitle',
  'type'  => 'text',
  'label' => 'Subtitle',
])
```

### 17. WP Editor

```php
$this->add_control([
  'id'    => 'subtitle',
  'type'  => 'text',
  'label' => 'Subtitle',
])
```