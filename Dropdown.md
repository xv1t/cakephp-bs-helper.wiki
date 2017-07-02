# Dropdown Syntax
```php
bs::dropdown(string $title, array $items, array $options)
```

# Dropup
```php
bs::dropup(string $title, array $items, array $options)
```

# Example
```php
$this->bs->dropdown("Button1", [
    "Menu item 1" => "http://www.net",
    "Menu item 2" => [
       'title' => 'Menu tem',
       'href' => "...",
       'li' => [ /* options for li wrap */ ],
       /* custom options for a */
       'data-id' => 324
    ]
  ],
  [
    'btn' => [/* button options*/], 
    'ul' => [/* options for ul */],
    'tagName' => 'div', //default tag for wrap, for nav you can set to `li`
  ]
);
```