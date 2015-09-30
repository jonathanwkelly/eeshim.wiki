```
@param  array  $errors 
@param  array  $errorData
@return mixed
function fail($errors, $errorData)
```

At any point in your [[run()]] method, you can invoke `fail()` to stop execution and invoke the closure. 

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