# icon()
```php
bs::icon(string $class, array $options = [], string $content = '')
```
This method automaticaly identificate of collections: `glyphicons`, `font-awesome`

Tags of this icons are:

Icons | tag | identify class word
------|-----|---------
[Font Awesome](http://fontawesome.io/icons/) | `i` | `fa-`
[Glyphicons](http://getbootstrap.com/components/#glyphicons)  | `span` | `glyphicon-`

Examples
```php
$this->bs->icon("fa-file");
```
HTML
```html
<i class="fa fa-file" aria-hidden="true"></i>
```
Glyphicon example
```php
$this->bs->icon("glyphicon-search");
```
HTML
```html
<i class="glyphicon glyphicon-search" aria-hidden="true"></i>
```


# icontext()
This function return text with icon
```php
bs::icontext( string $content, string $class = "fa-star", array $options = [])
```
`$options` - is a standart options for Html::tag() method, except `icon_align`.

`icon_align` default is `left` of the string, but you can set to `right`
```php
$this->bs->icontext("Button1", "fa-user", [
  "icon_align" => "right"
]);
```
Returns
```html
Button <i class="fa fa-user" aria-hidden="true"></i>
```

Examples
```php
$this->bs->icontext("Delete", "fa-trash");
```

