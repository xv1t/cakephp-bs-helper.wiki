# Navs
[element](http://getbootstrap.com/components/#nav), [js](http://getbootstrap.com/javascript/#tabs)

# navbar
[Documentation](http://getbootstrap.com/components/#navbar)
## Properties
1. Brand
2. [Brand image](http://getbootstrap.com/components/#navbar-brand-image)
3. Position fixed: [top](http://getbootstrap.com/components/#navbar-fixed-top), [bottom](http://getbootstrap.com/components/#navbar-fixed-bottom)
4. Color [inverse](http://getbootstrap.com/components/#navbar-inverted): `boolean`
5. [Static](http://getbootstrap.com/components/#navbar-static-top) top: `boolean`

## Elements
1. nav
2. [Form](http://getbootstrap.com/components/#navbar-forms)
3. [Text](http://getbootstrap.com/components/#navbar-text)
4. [Button](http://getbootstrap.com/components/#navbar-buttons)

```php
$this->Bs3->navbar([
  "elements" => [
     "brand" => "Brand text",
     "nav/left" => [
        "Action1" => "http://...",
        "Action21/active" => "http://...",
        "Action1/disabled" => "http://...",
        "Action2" => [
           "href" => "http://",
           "onclick" => "alert(true); return false",
           "class" => [
              "disabled"
           ]
        ]
     ],
     "text/left" => "",
     "form/right" => ""
  ]
]);
```

# Panel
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