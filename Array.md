### `Arr::accessible()`
The `Arr::accessible` method determines if the given value is array accessible:

```php
use AdvancedAds\Framework\Utilities\Arr;
 
$is_accessible = Arr::accessible(['a' => 1, 'b' => 2]); // true

$is_accessible = Arr::accessible(new ArrayAccess()); // true

$is_accessible = Arr::accessible('abc'); // false
 
$is_accessible = Arr::accessible(new stdClass); // false
```

***

### `Arr:: exists()`
The `Arr:: exists method checks that the given key exists in the provided array:

```php
use AdvancedAds\Framework\Utilities\Arr;
 
$array = ['name' => 'John Doe', 'age' => 17];
 
$exists = Arr::exists($array, 'name'); // true
 
$exists = Arr::exists($array, 'salary'); // false
```