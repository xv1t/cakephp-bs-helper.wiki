http://getbootstrap.com/components/#progress

# Syntax
```php
string bs::progressbar(integer|array value, array $options = []);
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
  'striped'
]
```
Classes for animate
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
$this->bs->progressbar([[35, 'danger', 'striped', 'animated']])
```
HTML
```html
<div class="progress">
  <div class="progress-bar progress-bar-danger progress-bar-striped active" role="progressbar" aria-valuenow="45" aria-valuemin="0" aria-valuemax="100" style="width: 35%">
    <span class="sr-only">35% Complete</span>
  </div>
</div>
```
# Full stacked example
```php

$this->bs->progressbar([
  [35, 'success', 'label' => '{{VALUE}}% of success'],
  [20, 'warning', 'striped', 'active', 'label' => true, 'id' => 'warningBar'],
  [10, 'danger', 'onclick' => 'alert(true)']
], [
  'id' => 'myProgress'
]);
```
HTML
```html
<div id="myProgress" class="progress">
  <div class="progress-bar progress-bar-success" style="width: 35%">
    35% of success
  </div>
  <div id="warningBar" class="progress-bar progress-bar-warning progress-bar-striped" style="width: 20%">
    20%
  </div>
  <div class="progress-bar progress-bar-danger" onclick="alert(true)" style="width: 10%">
    <span class="sr-only">10% Complete (danger)</span>
  </div>
</div>
```