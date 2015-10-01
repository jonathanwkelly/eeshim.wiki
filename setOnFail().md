> _NOTE: Helper methods are inherited from the parent class. No need to create them in your shim class._

```
@param closure $func
@return object $this (chainable)
public function setOnFail($func)
```

The callback will receive two arguments. The first is an array of error messages and the second an array of error data.

```php
// ./third_party/eeshim/shims/myShim.php
class eeshim_myShim extends eeshim_parent
{
    public function run()
    {
        return $this->fail(
            array('error1', 'error2'),
            array('data1', 'data2')
        );
    }
}
```

```php
$obj = ee()->eeshim_model->myShim($params);

$obj->setOnFail(function($errors, $data)
{
    // executed when run() calls $this->fail()
});

$obj->run();
```