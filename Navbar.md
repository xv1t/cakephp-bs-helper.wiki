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
     "brand" => [
       "text" => "Brand text",
       "image" => "image-logo.png"
     ],
     "nav/left" => [
        "Action1" => "http://...",
        "-", //separator,
        "separator",
        "-------", //separator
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
     "form/right" => "",
     "button/left" => "Button1"
  ]
]);
```

