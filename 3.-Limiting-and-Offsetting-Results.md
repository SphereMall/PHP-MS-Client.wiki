### Limiting and Offsetting Results

```php
// limit the number of resources returned:
$client->products()
       ->limit(5)
       ->all();

// offset the results (page 2):
$client->products
       ->limit(10, 10)
       ->all();
```