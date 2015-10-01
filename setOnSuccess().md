> _NOTE: Helper methods are inherited from the parent class. No need to create them in your shim class._

```
@param closure $func
@return object $this (chainable)
public function setOnSuccess($func)
```

The callback will receive a single argument as an array.

```php
$obj = ee()->eeshim_model->myShim($params);

$obj->setOnSuccess(function($successData)
{
    // ...
});
```