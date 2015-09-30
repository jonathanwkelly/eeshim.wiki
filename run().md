**Initialization**
The only method _required_ for your shim is `run()`.

```php
@param void
@return mixed
run()
```

Depending on what the shim is meant to do, you may or may not need to invoke the success/fail closure. For instance, if we are simply trimming content and returning, our `run()` method can return the trimmed content and we're done. For shims that use logic to determine if processing was a success or failure, we would want to invoke the `success()` or `fail()` closures at some point.

**Invoke** [[success()]]   
```php
function run()
{
    // I've determined we're good
    $this->success(array(
        'param1' => 'return this value'
    ));
}
```

**Invoke** [[fail()]]   
```php
function run()
{
    // I've determined there were problems
    $this->fail(array(
        'this error happened',
        'this one too!'
    ), array(
        'param1' => 'here is some error data'
    ));
}
```

**Do Something Else**
```php
function run()
{
    // output some JSON content
    @ob_end_clean();
    header('Content-Type: application/json');
    http_response_code(200);

    exit(json_encode(array(
        'foo' => 'bar'
    )));
}
```