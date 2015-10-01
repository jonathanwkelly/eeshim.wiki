```
@param  array
@return mixed
protected function success($data)
```

At any point in your [[run()]] method, you can call `success()` to stop execution and invoke the closure. 

```php
class eeshim_myShim extends eeshim_parent
{
    function run()
    {
        if($this->getParam('timeToCheck') > time())
            return $this->success(array('msg' => 'That timestamp is from the future'));
    }
}
```

The call to `success()` can be used as nothing more than to set the success data to then be accessed by the calling code.

```php
$obj = ee()->eeshim_model->myShim($params);

$obj->run();

$data = $obj->getSuccessData();
```

When a success closure is present, it will be invoked at the time `success()` is called.

```php
ee()->eeshim_model
    ->myShim($params)
    ->setOnSuccess(function($data)
    {
        // executed when run() calls $this->success()
    })
    ->run();
```