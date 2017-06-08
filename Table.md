Method `bs::table()` - is a simply logic for organization classic CakePHP find result data to a HTML table;

# Syntax
```php
$this->bs->table($options = array(), $data = array());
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
      "created" => "2017-09-01 13:23:09"
    ]
  ],
  [
    "Post" => [
      "id" => 2,
      "title" => "Post test 2",
      "author" => "And. Voron",
      "created" => "2017-09-01 14:23:09"
    ]
  ],
  [
    "Post" => [
      "id" => 3,
      "title" => "Post test 3",
      "author" => "Selm. Nagel",
      "created" => "2017-09-01 16:23:09"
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