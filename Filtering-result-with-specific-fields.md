### Filtering result with specific fields

```php
// Get resource by id with specific fields:
$client->products()
       ->fields(['id', 'title'])
       ->get($productId);
       
// Get list of resources with specific fields:
$client->products()
       ->fields(['id', 'title'])
       ->limit(10)
       ->all();
```
### Filtering Results
`Equal` filter with product title:
```php
$client->products()
       ->filter([
            'title' => [FilterOperators::EQUAL => 'product title'],
            ])
       ->limit(1)
       ->all();
```
`Not equal` filter with product title:
```php
$client->products()
       ->filter([
            'title' => [FilterOperators::NOT_EQUAL => 'product title'],
            ])
       ->limit(1)
       ->all();
```
`Like` filter with product title (%product title%):
```php
$client->products()
       ->filter([
            'title' => [FilterOperators::LIKE => 'product title'],
            ])
       ->limit(1)
       ->all();
```
Left `like` filter with product title (%product title):
```php
$client->products()
       ->filter([
            'title' => [FilterOperators::LIKE_LEFT => 'product title'],
            ])
       ->limit(1)
       ->all();
```
Right `like` filter with product title (product title%):
```php
$client->products()
       ->filter([
            'title' => [FilterOperators::LIKE_RIGHT => 'product title'],
            ])
       ->limit(1)
       ->all();
```
`Greater than` filter with product price (price > 60000):
```php
$client->products()
       ->filter([
            'price' => [FilterOperators::GREATER_THAN => 60000],
            ])
       ->limit(1)
       ->all();
```
`Less than` filter with product price (price < 60000):
```php
$client->products()
       ->filter([
            'price' => [FilterOperators::LESS_THAN => 60000],
            ])
       ->limit(1)
       ->all();
```
`Greater or equal than` filter with product price (price >= 60000):
```php
$client->products()
       ->filter([
            'price' => [FilterOperators::GREATER_THAN_OR_EQUAL => 60000],
            ])
       ->limit(1)
       ->all();
```
`Less or equal than` filter with product price (price <= 60000):
```php
$client->products()
       ->filter([
            'price' => [FilterOperators::LESS_THAN_OR_EQUAL => 60000],
            ])
       ->limit(1)
       ->all();
```

`Is null` filter with product titleMask (titleMask == null):
```php
$client->products()
       ->filter([
            'titleMask' => [FilterOperators::IS_NULL => 'null'],
            ])
       ->limit(1)
       ->all();
```

`In` filter with list if values for field (title IN ('title1', 'title2')):
```php
$client->products()
       ->in('title', ['title1', 'title2'])
       ->all();
```