# Syntax
```php
$this->bs->navtabs(array $tabs, array $options = []);
```

# Tabs
Simple format
```php
$tabs = [
  'Title' => 'Content',
  'Title 2' => 'Content 2',
];
```
Full format options
```php
$tabs = [
  //tab one
  [
    /*All options for pane without header key*/
  ],
  //tab two
  'Title1' => [
    'header' => 'Title changed', //reassign nav header
    'content' => 'Content of pane',
    'li' => [], //options for ul.nav > li
    'a' => [], //options for ul.nav > li > a,
    //Other options wil be applied for pane: div.tab-content > div.tab-pane
  ],
  //tab three and ...
];
```
## Dropdown tab
```php
$tabs = [
  "Simple tab" => 'Simple content pane',
  "Dropdown tab" => [
    "dropdown" => true,
    "items" => [
        "Menu item 1" => "content 1",
        "Menu item 2" => "content 2"
     ]
  ]
];
```
## Hide tab
Set a class of `li` add `hide`
```php
$tabs = [
  "tab1" => "content1",
  "tab2" => [
    "li" => [
      "class" => "hide"
     ]
  ]
];
```

# Options
```php
$options = [
  'nav' => [/*options for 'nav'*/],
  'content' => [/*options for tab-content*/],
  'active_index' => 2, //active tab number in array
  'active_tab' => 'Title 23', //set active tab by header
  /* options for main element*/
  'id' => 'tabElement',
];
```

# Simple structure
```html
<div class="navtabs">
  <ul class="nav nav-tabs" role="tablist">...</ul>
  <div class="tab-content">...</div>
</div>
```


```html
<div class="navtabs">
  <ul class="nav nav-tabs" role="tablist">
    <li role="presentation" class="active"><a href="#home" aria-controls="home" role="tab" data-toggle="tab">Home</a></li>
    <li role="presentation"><a href="#profile" aria-controls="profile" role="tab" data-toggle="tab">Profile</a></li>
    <li role="presentation"><a href="#messages" aria-controls="messages" role="tab" data-toggle="tab">Messages</a></li>
    <li role="presentation"><a href="#settings" aria-controls="settings" role="tab" data-toggle="tab">Settings</a></li>
  </ul>
  <div class="tab-content">
    <div role="tabpanel" class="tab-pane active" id="home">...</div>
    <div role="tabpanel" class="tab-pane" id="profile">...</div>
    <div role="tabpanel" class="tab-pane" id="messages">...</div>
    <div role="tabpanel" class="tab-pane" id="settings">...</div>
  </div>
</div>
```