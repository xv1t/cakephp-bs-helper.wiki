Method `bs::table()` - is a simply logic for organization classic CakePHP find result data to a HTML table;

# Syntax
```php
$this->bs->table(
     $options = array(), 
     $data = array(), 
     $advanced_options = array() //optional
  );
```
Example for generate `data` in the controller:
```php
$data = $this->Post->find('all');
$this->set(compact('data'));
```
Content of data, example:
```php
$data = [
  [
    "Post" => [
      "id" => 1,
      "title" => "Post test 1",
      "author" => "And. Voron",
      "home_page" => "http://andhomepage.me",
      "created" => "2017-09-01 13:23:09",
      "done" => false
    ]
  ],
  [
    "Post" => [
      "id" => 2,
      "title" => "Post test 2",
      "author" => "And. Voron",
      "home_page" => "http://andhomepage.me",
      "created" => "2017-09-01 14:23:09",
      "done" => false
    ]
  ],
  [
    "Post" => [
      "id" => 3,
      "title" => "Post test 3",
      "author" => "Selm. Nagel",
      "home_page" => "http://selmanagel.me",
      "created" => "2017-09-01 16:23:09",
      "done" => true
    ]
  ],
];
```

In the view
```php
echo $this->bs->table([
  "modelName" => "Post",
  "fields" => [
     "title",
     "author",
     "created"
  ]
], $data);
```
HTML
```html
<table modelName="Post" primaryKey="Post.id" class="table">
  <thead>
    <tr>
      <th data-fieldname="Post.title" data-type="string">Title</th>
      <th data-fieldname="Post.author" data-type="string">Author</th>
      <th data-fieldname="Post.created" data-type="datetime">Created</th>
    </tr>
  </thead>
  <tbody>
    <tr data-id="1">
      <td>Post test 1</td>
      <td>And. Voron</td>
      <td>2017-09-01 13:23:09</td>
   </tr>
    <tr data-id="2">
      <td>Post test 2</td>
      <td>And. Voron</td>
      <td>2017-09-01 14:23:09</td>
   </tr>
    <tr data-id="3">
      <td>Post test 3</td>
      <td>Selm. Nagel</td>
      <td>2017-09-01 16:23:09</td>
   </tr>
  </tbody>
</table>
```
## Options
`modelName` - string, required. Class of model

`primaryKey` - string, optional. Full field name, suach as: `Post.id`

`fields` - array of fields elements

`tfoot` - aggregate values for `tfoot` row

Other options - is a standart tag options

## Data
## Custom of rows and cells
For custom style `rows` or `cells` - use logic before `$data` processing, for example, in the Controller
```php
$data = $this->Post->find('all');

//Modify custom datums by our conditions
foreach ($data as $i => $datum){
  //Logic for change row options
  if ($datum["Post"]["done"]){
    $data[$i]["_tr"]["class"] = "success"
  }

  //Logic for change cell options and content for specific table column "Post.author"
  $data[$i]["__td"]["Post.author"] = 
     $this->Html->link(
       $datum["Post"]["author"], 
       $datum["Post"]["home_page"], 
       [
         "target" => "_blank"
       ]
     );
}

//send data to the view
$this->set(compact('data'));
```
HTML output, pay attention on the cells with `Author`, and `row` with id=3
```html
<table modelName="Post" primaryKey="Post.id" class="table">
  <thead>
    <tr>
      <th data-fieldname="Post.title" data-type="string">Title</th>
      <th data-fieldname="Post.author" data-type="string">Author</th>
      <th data-fieldname="Post.created" data-type="datetime">Created</th>
    </tr>
  </thead>
  <tbody>
    <tr data-id="1">
      <td>Post test 1</td>
      <td><a href="http://andhomepage.me" target="_blank">And. Voron</a></td>
      <td>2017-09-01 13:23:09</td>
   </tr>
    <tr data-id="2">
      <td>Post test 2</td>
      <td><a href="http://andhomepage.me" target="_blank">And. Voron</a></td>
      <td>2017-09-01 14:23:09</td>
   </tr>
    <tr data-id="3" class="success">
      <td>Post test 3</td>
      <td><a href="http://selmanagel.me" target="_blank">Selm. Nagel</a></td>
      <td>2017-09-01 16:23:09</td>
   </tr>
  </tbody>
</table>
```
### Custom row
Use `__tr` for each element of your `$data` array
```php
$data[0]["__tr"] = [
  "class" => "danger"
]
```
### Custom cell
Only for specific table column/field.
Add a key `__td` with key of fieldname, for example: `$data[$i]["__td"]["Post.author"]`
Examples:
```php
$data[0]["__td"]["Post.author"] = "Value is changed"; //other string
$data[1]["__td"]["Post.author"] = "<a href=\"goo.gl\">Go?</a>"; //added html tagged block

//full tag options 
$data[2]["__td"]["Post.author"] = [
  "content" => "My value",
  "class" => "info",
  "onclick" => "alert(true)"
];
```

## Advanced options
Third argument in the method `bsHalper::table()`

### Mode
`mode` key in the `advanced_optins` array. Configuration type of returning result.
```php
[
  "mode" => "html"
]
```

Mode  | return type | comment     |Default
------|---------|---|--------
`html`  | string | Full html code with rendered and custom values, all tags | html
`table` | string | Only `table` structure with values without styles, and tags in the cells. For the exporting html table in the Office Application, such as: LibreOffice, MS Office
`tr`    |  string |Generate only one row code with `tr` tag. For the reload `tr` element via AJAX
`tfoot` | string | Only tfoot `tr` row element. Use for AJAX
`csv`   |  string |Text data CSV formatted
`config`|  array | Only return full configuration array: `columns`, `options` and other settings



