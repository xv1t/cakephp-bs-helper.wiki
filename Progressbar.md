http://getbootstrap.com/components/#progress

# Syntax
```php
bs::progressbar()
```

# Contextual
Color types
```php
[
  'success', 'info', 'warning', 'danger', /*default style, without contextual*/
]
```

Background types
```php
[
  'striped', 'animated'
]
```
Classes
```php
[
  'active'
]
```

## Example
Simple example
```php
$this->bs->progressbar(45);
```
html
```html
<div class="progress">
  <div class="progress-bar" role="progressbar" aria-valuenow="45" aria-valuemin="0" aria-valuemax="100" style="width: 45%">
    <span class="sr-only">45% Complete</span>
  </div>
</div>
```
Coloring
```php
$this->bs->progressbar_danger_striped_animated(35)
```
HTML
```html
<div class="progress">
  <div class="progress-bar progress-bar-danger progress-bar-striped active" role="progressbar" aria-valuenow="45" aria-valuemin="0" aria-valuemax="100" style="width: 35%">
    <span class="sr-only">35% Complete</span>
  </div>
</div>
```