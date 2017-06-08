Understanding buttons: [http://getbootstrap.com/css/#buttons](http://getbootstrap.com/css/#buttons)
# Contextual styles
Coloring: `default`, `primary`, `success`, `info`, `warning`, `danger`, `link`

Size: `lg`, `sm`, `xs`

Additional classes: `active`, `disabled`

# Tag of button
Tags used: `button`, `a`, `input`

# Syntax
```php
//Regular syntax
$this->bs->btn($options = array(), $content = "");

//example
$this->bs->btn(
  [
    "primary", "lg", 
    "onclick" => "alert(123)", 
    "id" => "btn1"
  ], 
  "Button1"
);

//quick syntax
$this->bs->btn()
```

Minimal
```php
  $this->btn("Button");
```
HTML
```html
<button class="btn btn-default" type="button">Button1</button>
```
# Magic syntax
After the method `btn` you can add a any contextual words, for example
```php
  $this->bs->btn_primary_lg_active("Button1");
```
HTML
```html
<button class="btn btn-primary btn-lg active" type="button">Button1</button>
```
