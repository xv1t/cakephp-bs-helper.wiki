Main link for understanding `Grid system`: http://getbootstrap.com/css/#grid
# Screen Devices
[Devices](http://getbootstrap.com/css/#grid-options): `lg`, `md`, `sm`, `xs`

# Default options for devices
Default col counts for devices:

Device | cols count | col size
-------|------------|--------
lg     |4           | 3
md     |3           | 4
sm     |2           | 6
xs     |1           | 12

# Syntax
```php
$this->bs->row($elements = [], $options = []);
```
## elements
`array` of elements.
```php
//by the variables
$this->bs->row([ $element1, $element2, $element3, $element4, ], $options = []);
```

```php
//strings
$elements = ["col1", "col2", "col3", "col4", "col5", "col6"];
```
### Element options
#### Content
```php
[
   "content" => "Its a column text"
]
```
#### [Column width](http://getbootstrap.com/css/#grid-options)
Column width by any device: `lg`, `md`, `sm`, `xs`. Put device name as `key`, and number as a `value`
```php
[
  "lg" => 3,
  "md" => 6
]
```
#### [Offseting](http://getbootstrap.com/css/#grid-offsetting)
Put key `offset`, for array of pair values for all, or any devices
```php
[
  "offset" => [
     "md" => 4,
     "lg" => 2
  ]
]
```
#### [Ordering](http://getbootstrap.com/css/#grid-column-ordering)
```php
[
  "push" => [
    "md" => 3,
    "lg" => 2
  ],
  "pull" => [
    "md" => 7,
    "lg" => 5
  ]
]
```
#### [Responsive Resets](http://getbootstrap.com/css/#grid-responsive-resets)
Key `clearfix` with array of list your need devices
```php
[
  "clearfix" => ["lg", "md"]
]
```

### Element examples
```php
$elements = [
  [
    "content" => "col1",

    //custom sizes for this cell, optional
    "lg" =>  5, //make class: col-lg-5
    "md" =>  3, //make class: col-md-3
    "sm" =>  6, //make class: col-sm-6
    "xs" => 12, //make class: col-xs-12

    //reseting row, by this cell
    "clearfix" => [ "lg", "md" ], // custom list for any device    

    //offset for other device, optional
    "offset" => [  
        "lg" => 2, //make class: col-lg-offset-2
        "md" => 6, //make class: col-md-offset-6
        "sm" => 3, //make class: col-sm-offset-3
    ]
    
    // ordering
    "push" => [
        "lg" => 3
    ],
    "pull" => [
         "lg" => 4
    ]
  ], //end of first element ======================
  [
    "content" => "col1",

    //custom sizes for this cell, optional
    "lg" =>  5, //make class: col-lg-5
    "md" =>  3, //make class: col-md-3
    "sm" =>  6, //make class: col-sm-3
    "xs" => 12, //make class: col-xs-3

    //offset for other device, optional
    "offset" => [  
        "lg" => 2, //make class: col-lg-offset-3
        "md" => 6, //make class: col-md-offset-3
        "sm" => 3, //make class: col-sm-offset-3
    ]
    
    // ordering
    "push" => [
        "lg" => 3
    ],
    "pull" => [
         "lg" => 4
    ]
  ], //end of second element =======================
  // and more...
];
```
## Mixed elements syntax
```php
$elements = [
  "col1",
  [
    "content" => "co2",
    "md" => 4,
    "offset" => [
       "md" => 6,
    ]
  ],
  "col3",
  [
    "content" => "col4",

    //custom sizes for this cell, optional
    "lg" =>  5, //make class: col-lg-5
    "md" =>  3, //make class: col-md-3
    "sm" =>  6, //make class: col-sm-3
    "xs" => 12, //make class: col-xs-3

    //offset for other device, optional
    "offset" => [  
        "lg" => 2, //make class: col-lg-offset-3
        "md" => 6, //make class: col-md-offset-3
        "sm" => 3, //make class: col-sm-offset-3
    ]
    
    // ordering
    "push" => [
        "lg" => 3
    ],
    "pull" => [
         "lg" => 4
    ]
  ], //end of  element ======================
]);
```
## options
**options** - is optional
```php
$options => [
  //custom col count for any device, optionl
  "lg" => 4, // Calculating size 12/4 = 3,  optional, default 4
  "md" => 3, // Calculating size 12/3 = 4,  optional, default 3
  "sm" => 2, // Calculating size 12/2 = 6,  optional, default 2
  "xs" => 1  // Calculating size 12/1 = 12, optional, default 1
];
```
# Grid examples
## Simple quick columns
```php
echo $this->bs->row(
  ["col1", "col2", "col3", "col4", "col5", "col6"]
);
```
Html
```html
<div class="row">
  <div class="col-lg-3 col-md-4 col-sm-6 col-xs-12">col1</div>
  <div class="col-lg-3 col-md-4 col-sm-6 col-xs-12">col2</div>
  <div class="col-lg-3 col-md-4 col-sm-6 col-xs-12">col3</div>
  <div class="col-lg-3 col-md-4 col-sm-6 col-xs-12">col4</div>
  <div class="col-lg-3 col-md-4 col-sm-6 col-xs-12">col5</div>
  <div class="col-lg-3 col-md-4 col-sm-6 col-xs-12">col6</div>
</div>
```
## Custom grid sizes for all cols and cells
```php
echo $this->bs->row(
  ["col1", "col2", "col3", "col4", "col5", "col6"], 
  [
     "lg" => 2,
     "md" => 6
  ]
);
```
html
```html
<div class="row">
  <div class="col-lg-6 col-md-2 col-sm-6 col-xs-12">col1</div>
  <div class="col-lg-6 col-md-2 col-sm-6 col-xs-12">col2</div>
  <div class="col-lg-6 col-md-2 col-sm-6 col-xs-12">col3</div>
  <div class="col-lg-6 col-md-2 col-sm-6 col-xs-12">col4</div>
  <div class="col-lg-6 col-md-2 col-sm-6 col-xs-12">col5</div>
  <div class="col-lg-6 col-md-2 col-sm-6 col-xs-12">col6</div>
</div>
```
## Custom elements
```php
$this->bs->row([
    [
        "content" => "A.B.C.D.",
        'md' => 8,
        'lg' => 6,
        'offset' => [
            //'md' => 3
        ],
    ],
    "cell 1",
    "cell V",
    [
        "content" => "cell B",
        "offset" => [
            "md" => 3
        ]
    ],
    "cell 1",
    "cell V",
    "cell B",
], [
    "md" => 2
]) 
```
html
```html
<div class="row">
  <div class="col-lg-6 col-md-8 col-sm-6 col-xs-12">A.B.C.D.</div>
  <div class="col-lg-3 col-md-6 col-sm-6 col-xs-12">cell 1</div>
  <div class="col-lg-3 col-md-6 col-sm-6 col-xs-12">cell V</div>
  <div class="col-lg-3 col-md-6 col-md-offset-3 col-sm-6 col-xs-12">cell B</div>
  <div class="col-lg-3 col-md-6 col-sm-6 col-xs-12">cell 1</div>
  <div class="col-lg-3 col-md-6 col-sm-6 col-xs-12">cell V</div>
  <div class="col-lg-3 col-md-6 col-sm-6 col-xs-12">cell B</div>
</div>
```