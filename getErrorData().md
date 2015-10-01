> _NOTE: Helper methods are inherited from the parent class. No need to create them in your shim class._

```php
$obj = ee()->eeshim_model->myShim($params)->run();

if($obj->hasErrors())
    $errorData = $obj->getErrorData();
```