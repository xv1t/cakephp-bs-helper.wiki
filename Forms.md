# Syntax
```php
bs::form(string $modelName, array $options = array());

//example
$this->bs->form("User", []);
```
# Contextual magic method
Contextual avialable for form: `inline`, `horizontal`
```php
$this->bs->form_inline("Post", $options);
//or
$this->bs->form_horizontal("Post", $options);
```
Or manually give contextual word in any place in the options array:
```php
$this->bs->form("Post", ["horizontal", /*other options*/]);
```

# Options
## Header
Header can be: a simple string, tagged html text, or nothing.
Header is a optional option, not required

String, was be formatted in `h2`
```php
[
  "header" => "Datum options"
];
```

But you can set custom header text:
```php
[
  "header" => "<h1>Header of form <small>description</small></h1>"
]
```
## Fields
```php
[
  "fields" => [
    "Post.header", 
    "Post.author", 
    "Post.date", 
    "Post.approved", 
    "Post.post_type_id"
  ]
]
```
This simple construction make all `input` into `row` elements

## Fieldsets
This construction is a grouped field lists impose under the `row` collection.
For example, we are have a fields:
```php
$fields = [
  "Post.header", 
  "Post.author", 
  "Post.date", 
  "Post.approved", 
  "Post.post_type_id", ];
```
Group it by fieldsets
```php
[
  "fieldset" => [
     [
       "legend" => "Fields group",
       "fields" => [
         "Post.header", 
         "Post.author", 
         "Post.date",        
       ],
       "row" => [ //options for row
         "md" => 2, //set the columns count 2 for this fieldset
       ]
     ],
     [
       "legend" => "Other fields",
       "fields" => [
         "Post.approved", 
         "Post.post_type_id"
       ]
     ] 
   ]; //end of fieldsets
]
```
### Legend
For generating individual `<legend>` title for fieldset. Optional
```php
[
  "legend" => "Group of fields"
]
```
### Fields
Array of fields by mask `Modelname.field`, or `field` of the current model.

Simple list of fields
```php
[
  "fields" => [
    "Post.header", 
    "Post.author", 
    "Post.date", 
    "Post.approved", 
    "Post.post_type_id"
  ]
]
```
Advanced field options. You can type any valid options for the standart `Form::input()` method
```php
[
  "fields" => [
    "Post.header" => [
      "onchange" => "change_trigger()",
      "placeholder" => "Post header"
    ], 
    "Post.author" => [
      "class" => "text-danger"
    ], 
    "Post.date", 
    "Post.approved", 
    "Post.post_type_id"
  ]
]
```
Fields of the current form model `Post`
```php
[
  "fields" => [
    "header", 
    "author", 
    "Post.date", 
    "approved", 
    "post_type_id"
  ]
]
```
But fields of other model, you must type a full field name with model, for example in the form for model `Post`,
set then field `Author.name`
### Custom field
You can instead the fieldname type a full html code of the field, or any custom code block
```php
[
  "fields" => [
    "header", 
    "<input type=\"text\" name=\"data[Author][name]\">", 
    "Post.date", 
    "<p>Custom text</p>", 
    "post_type_id"
  ]
]
```
If the tag's symbols `<` or `>` in the field string, then you code put in the `row` as is

### Hidden fields
Key `hidden` is a array of fields
```php
$this->bs->form("Model", [
  'hidden' => [
     'parent_id',
     'stacked_object_id' => [
       'data-field-type' => 'manual'
     ]
  ],
  'fields' => [ /* Fields of model */ ]
]);
```

### Row options
For the custom `row` options add a key `row` and options (column count) for the method `bs::row()`
```php
[
  "row" => [
    "md" => 6
  ]
]
```
## Button
Button options is the `btn` key in the options array, not required = optional;
If the button not given, `bs::form()` generated standart submit button in the tag `input`;
```php
[
  "btn" => "Submit, please"
]
```
Or insert your custom HTML code for button
```php
[
  "btn" => $this->bs->btn_submit_primary("Click me")
]
```
Or hide button from the `form`
```php
[
  "btn" => false
]
```
Many buttons, put HTML code into array of string, or function generators
```php
[
  "btn" => [
    $this->bs->btn_warning("Cancel"),
    $this->bs->btn_submit("Save"),
    $this->bs->btn("Close"),
  ]
]
```

Defaultly all form buttons place into `btn-group` and `pull-rigth` class;

