> _NOTE: Helper methods are inherited from the parent class. No need to create them in your shim class._

```
@param void
@return boolean
protected function hasErrors()
```

```php
$obj = ee()->eeshim_model->myShim($params);

$obj->run();

if($obj->hasErrors())
{
    $errors = $obj->getErrors();
}
```