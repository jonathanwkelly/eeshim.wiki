```
@param  array
@return mixed
function success($data)
```

At any point in your [[run()]] method, you can invoke `$this->success()` to stop execution and invoke the success closure. 

```php
function run()
{
    if($this->getParam('timeToCheck') > time())
        return $this->success(array('msg' => 'That timestamp is from the future'));
}
```

See comments on [[Closure Invocation]].