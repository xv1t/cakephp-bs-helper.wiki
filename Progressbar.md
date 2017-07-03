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
# Stacked example
```php
$this->bs->progress([
  $this->bs->progressbar_success(35),
  $this->bs->progressbar(20, ['warning', 'striped']),
  $this->bs->progressbar_danger(10),
], [
  'id' => 'myProgress1'
]);


$this->bs->progressbar([
  [35, 'success'],
  [20, 'warning', 'striped'],
  [10, 'danger']
]);
```
HTML
```html
<div class="progress">
  <div class="progress-bar progress-bar-success" style="width: 35%">
    <span class="sr-only">35% Complete (success)</span>
  </div>
  <div class="progress-bar progress-bar-warning progress-bar-striped" style="width: 20%">
    <span class="sr-only">20% Complete (warning)</span>
  </div>
  <div class="progress-bar progress-bar-danger" style="width: 10%">
    <span class="sr-only">10% Complete (danger)</span>
  </div>
</div>
```