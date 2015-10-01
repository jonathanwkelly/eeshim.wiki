> _NOTE: Helper methods are inherited from the parent class. No need to create them in your shim class._

```
@param void
@return array
protected function getErrors()
```

```php
$obj = ee()->eeshim_model->myShim($params);

$obj->run();

if($obj->hasErrors())
{
    $errors = $obj->getErrors();
}
```

_NOTE: Even if [[fail()]] is called and passed a string as the first argument, e.g. `$this->fail('a string')`, the response will be an array._