## Example 1
```php
use pcrov\JsonReader\JsonReader;

$json = <<<'JSON'
{
    "type": "donut",
    "name": "Cake",
    "toppings": [
        { "id": 5002, "type": "Glazed" },
        { "id": 5006, "type": "Chocolate with Sprinkles" },
        { "id": 5004, "type": "Maple" }
    ]
}
JSON;

$reader = new JsonReader();
$reader->json($json);

while ($reader->read()) {
    if ($reader->type() === JsonReader::NUMBER) {
        printf("%s: %d\n", $reader->name(), $reader->value());
    }
}
$reader->close();
```
Output:
```
id: 5002
id: 5006
id: 5004
```


## Example 2

(With the JSON from example 1 in a file named "data.json".)

```php
use pcrov\JsonReader\JsonReader;

$reader = new JsonReader();
$reader->open("data.json");

while ($reader->read("type")) {
    echo $reader->value(), "\n";
}
$reader->close();
```
Output:
```
donut
Glazed
Chocolate with Sprinkles
Maple
```

---