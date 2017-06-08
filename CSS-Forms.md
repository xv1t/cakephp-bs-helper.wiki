#Syntax
```php
$this->bs->form($modelName, $options = array());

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
## Fieldsets
All fields logically grouped by the fieldsets. For example
```
$fields = [
  "Post.header", 
  "Post.author", 
  "Post.date", 
  "Post.approved", 
  "Post.post_type_id", ];
```
Group it
## Button