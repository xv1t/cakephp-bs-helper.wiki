Understanding buttons: [http://getbootstrap.com/css/#buttons](http://getbootstrap.com/css/#buttons)
# Contextual styles
Coloring: `default`, `primary`, `success`, `info`, `warning`, `danger`, `link`

Size: `lg`, `sm`, `xs`

Additional classes: `active`, `disabled`

# Tag of button
Tags used: `button`, `a`, `input`

# Syntax
Minimal
```php
  $this->btn("Button");
```
# Magic syntax
After the method `btn` you can add a any contextual words, for example
```php
  $this->bs->btn_primary_lg_acive("Button1");
```
HTML
```html
<button class="btn btn-primary btn-lg active" type="button">Button1</button>
```
