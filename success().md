```
@param  array
@return mixed
function success($data)
```

At any point in your [[run()]] method, you can invoke `success()` to stop execution and invoke the closure. 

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