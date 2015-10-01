```
@param  string|array  $errors 
@param  array  $errorData
@return mixed
protected function fail($errors, $errorData)
```

At any point in your [[run()]] method, you can invoke `fail()` to stop execution and invoke the closure. 

```php
class eeshim_myShim extends eeshim_parent
{
    function run()
    {
        if($this->getParam('timeToCheck') < time())
            return $this->fail('That ship has sailed');
    }
}
```

The call to fail() can be used as nothing more than to set an error message to then be accessed by the calling code.

```php
$obj = ee()->eeshim_model->myShim($params);

$obj->run();

if($obj->hasErrors())
{
    $errors = $obj->getErrors();
}
```

When a fail closure is present, it will be invoked at the time fail() is called.

```php
ee()->eeshim_model
    ->myShim($params)
    ->setOnFail(function($errors, $data)
    {
        // executed when run() calls $this->fail()
    })
    ->run();
```