#Syntax
```php
$this->bs->form($modelName, $options = array());

//example
$this->bs->form("User", []);
```
# Contextual magic method
Contextual avialable for form: `inline`, `horizontal`
```php
$this->bs->form_inline("Post", $options);
//or
$this->bs->form_horizontal("Post", $options);
```