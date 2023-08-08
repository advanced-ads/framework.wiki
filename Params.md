Params class provides easy access to inputs from COOKIE, GET or POST variables.

We have these functions available in this utility class
1. `Params::get`
2. `Params::post`
3. `Params::server`
4. `Params::cookie`
5. `Params::env`
7. `Params::request`

The function signature is same for all the functions
```php
/**
 * @param string $id      Name of variable to get.
 * @param mixed  $default Default value to return if field is not found.
 * @param int    $filter  The ID of the filter to apply.
 * @param int    $flag    Associative array of options or bitwise disjunction of flags. If filter accepts options, flags can be provided.
 *
 * @return mixed
 */
Params::input( $id, $default = false, $filter = FILTER_DEFAULT, $flag = [] )
```

### Filters 
The [Types of filters](https://www.php.net/manual/en/filter.filters.php) manual page lists the available filters.

If omitted, FILTER_DEFAULT will be used, which is equivalent to [FILTER_UNSAFE_RAW](https://www.php.net/manual/en/filter.filters.sanitize.php). This will result in no filtering taking place by default.

### Examples
```php
use AdvancedAds\Framework\Utilities\Params;

/**
 * Example: Get a field from the query string.
 * Expected Result: If 'name' parameter exists in the query string, return its value; otherwise, return the default value 'Guest'.
 */
$result = Params::get( 'name', 'Guest' );

/**
 * Example: Get an integer ID from the query string with a minimum value of 1.
 * Expected Result: If 'user_id' parameter exists and is a valid positive integer, return its value; otherwise, return the default value 1.
 */
$result = Params::get('user_id', 1, FILTER_VALIDATE_INT, array('options' => array('min_range' => 1)));
```