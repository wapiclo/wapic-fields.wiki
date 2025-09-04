## As Composer
Wapic Fields can be installed through composer (recomended).

```composer require wapiclo/wapic-fields```

## As WordPress Plugin
- Download the installable WordPress [wapic-fields.zip](https://github.com/wapiclo/wapic-fields-wp-plugin/raw/main/wapic-fields.zip).
- Upload and active plugin from **WordPress → Plugins → Add New**
- After activation, next step is to configure your settings

## As theme and plugin include
- Download the source [wapic-fields.zip](https://github.com/wapiclo/wapic-fields-wp-plugin/raw/main/wapic-fields.zip).
- Extract the zip file.
- Copy the `wapic-fields` folder to your theme or plugin directory.
- Include the `wapic-fields.php` file in your functions.php on theme or main file on plugin.
- After installation, next step is to configure your settings

Your project structure will look like this:

```
plugin-or-theme/
│── wapic-fields/
│──── wapic-fields.php
│── functions.php
```
In functions.php, include the library:

```
if ( file_exists( __DIR__ . '/wapic-fields.php' ) ) {
    require_once __DIR__ . '/wapic-fields.php';
}
```
