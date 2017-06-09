1. Compose you table options with fields
2. Get config `$this->bs->table($options, $data, ["mode" => "config"])`
3. Render Filtering panel

Condition | number/int | Boolean | string | date | list
----------|------------|---------|--------|------|------
equal     |    Yes     |         | Yes    | Yes  |  
not equal |    Yes     |         | Yes    | Yes  |
more      |    Yes     |         |        | Yes  |
less      |    Yes     |         |        | Yes  |
between   |    Yes     |         |        | Yes  |
empty     |    Yes     |         | Yes    | Yes  |
is true   |            |  Yes    |        |      |
is false  |            |  Yes    |        |      |
in list   |    Yes     |         | Yes    |      |
not in list |  Yes     |         | Yes    |      |

Conditions chains types: `OR`, `AND`

Chains examples

Condition1 `AND` Condition2 `AND` Condition3

(Condition1 `AND` Condition2) `OR` Condition3

(Condition1 `AND` Condition2) `OR` (Condition3 `AND` Condition4)

(Condition1 `OR` Condition2) `AND` (Condition3 `OR` Condition4)

```
(1 OR 2) AND (3 AND 4) AND 5
(1OR   2)AND   (3AND     4)AND     5
```

```php
$chain = [
  ["1", "open", "OR" ],
  ["2", "close", "AND"],
  ["3", "open", "AND"],
  ["4", "close", "AND" ],
  ["5"]
];
```