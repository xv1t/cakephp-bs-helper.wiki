# Syntax
```php
ba::navbar(array $options = []);
```
# Options
```php
[
  /* contextual words */
  'header' => []
  'collapse' => []
]
```
## Contextual words
All contextual words a suffox of classes `navbar-`. For example, if you write `default`, then to render `navbar` will be added class `navbar-default`

Type | List           | Default
-----|----------------|---------
contextual | "default", "inverse", "fixed-bottom", "fixed-top", "static-top" | `default`

[Documentation](http://getbootstrap.com/components/#navbar)
## Example
```php
 $this->bs->navbar([
    "fixed-top",
    //"inverse",
    "header" => [
        "toggle" => true,
        "brand" => "Brand text",
        "image" => $this->Html->image('iolazr-logo32.png', [
                'height' => 20
            ]),
        'image' => $this->bs->icon('glyphicon glyphicon-globe')
    ],
    "collapse" => [
        [
            "type" => "nav",
            "items" => [
                'Link1' => [
                    "id" => "srtsd",
                   // 'active'
                ],
                $this->bs->icon('fa fa-file text-info') . " Документация" => [
                    //"disabled"
                    'href' => "#",
                    'active'
                ],
                "Menu 23" => [
                    'active',
                    "children" => [
                        "Link32" => "http://mirror.yandex.ru",
                        "-",
                        "Link 34" => [
                            "href" => "http://ya.ru",
                            "target" => "_blank",
                            "data-id" => "true34",
                            'disabled'
                        ],
                        "Link 35" => [
                            "url" => "",
                            "data-id" => "true34",
                            'active'
                        ],
                    ]
                ]
                
            ]
        ],
        [
            "type" => "button",
            "success", 
            "content" => $this->bs->icontext("Sign in", "glyphicon-envelope")
        ],
        [
            "type" => "text",
            "content" => "Simple text data"
        ],
        [
            "type" => "nav",
            "right",
            "items" => [
                "Linked to back" => "http:///wow.com",
                "Menu 23" => [
                    "children" => [
                        "Link 34" => "dfgsdgsdfg",
                        "Link d4" => [
                            "href" => "#",
                            "onclick" => "alert(true)"
                        ],
                    ]
                ]
            ]
        ]
        
    ]
]) 
```

