Params class provides easy access to inputs from COOKIE, GET or POST variables.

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