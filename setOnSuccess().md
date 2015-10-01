> _NOTE: Helper methods are inherited from the parent class. No need to create them in your shim class._

```
@param closure $func
@return object $this (chainable)
public function setOnSuccess($func)
```

The callback will receive a single argument as an array.

```php
// ./third_party/eeshim/shims/myShim.php
class eeshim_myShim extends eeshim_parent
{
    public function run()
    {
        return $this->success(
            array('someinfo', 'somemore')
        );
    }
}
```

```php
$obj = ee()->eeshim_model->myShim($params);

$obj->setOnSuccess(function($errors, $data)
{
    // executed when run() calls $this->success()
});

$obj->run();
```