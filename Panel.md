# Syntax
```php
bs::panel(array $options = [], string $content);
```

# Magic contextual syntax
```php
["default", "primary", "success", "info", "warning", "danger"]
```

Examples:
```php
$this->bs->panel_primary($options, $content);
//Equivalent
$this->bs->panel(["primary", /* other options */], $content);

```

# Options
```php
$options = [
  "primary", //contextual word
  "heading" => [
    "title" => "Title",
    "toolbar" => "...",
  ],
  "body_before" => "",
  "body" => "",
  "body_after"  => ""
  "footer" => ""
];
```
## Heading
Quick set of heading
```php
[
  "heading" => "Title of panel"
]
```
Full options for heading
```php
[ 
  "heading" => [
    "title" => "Title",
    "toolbar" => "...",
  ]
]
```
`toolbar` - is a string collection of group buttons, for example:
```php
[
  "heading" => [
    "title" = "Title of panel",
    "toolbar" => [
        $this->bs->btn_group([ 
          $this->bs->btn("Button1"), 
          $this->bs->btn_primary("Button2") 
        ]),
        $this->bs->btn_group([ 
          $this->bs->btn_danger( [
            $this->bs->btn( $this->bs->icontext("Button3", "fa-star") ), 
            $this->bs->btn("Button4") 
        ]),
     ]
  ]
]
```

Simple panel, default
```php
echo $this->bs->panel([
  "heading" => "Title",
  "body" => "This is body text",
  "footer" => "Footera"
]);
```
Has output:
```html
<div class="panel panel-default">
  <div class="panel-heading">Title</div>
  <div class="panel-body"></div>
  <div class="panel-footer">Footera</div>
</div>
```
```php
echo $this->bs->panel_success([
  "heading" => "Title",
  "body" => "This is body text",
  "footer" => "Footera"
]);
```


## Elements
1. `panel-heading` / `panel-title`
2. `table`, `list-group`
3. `panel-body`
4. `table`, `list-group`
5. `panel-footer`

Contextual types: 
1. `panel-default`
2. `panel-info`
3. `panel-warning`
4. `panel-danger`
5. `panel-succes`
6. `panel-primary`