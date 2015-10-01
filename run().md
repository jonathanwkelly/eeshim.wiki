```
@param   void
@return  mixed
@access  public
public function run()
```
Depending on what the shim is meant to do, you may or may not need to invoke the success/fail closures. For instance, if we are simply trimming content and returning, our `run()` method can return the trimmed content and we're done. For shims that use logic to determine if processing was a success or failure, we would want to call the [[success()]] or [[fail()]] methods at some point.
  
```php
class eeshim_myShim extends eeshim_parent
{
    public function run()
    {
        // bad
        if($this->getParam('val') !== 5)
            return $this->fail();

        // good
        return $this->success();
    }
}

/*
    echo ee()->eeshim_model->myShim(
        array('val' => 5),
        function() { return 'good!'; },
        function() { return 'bad!'; }
    );

    // outputs: good!
*/
```

**Without Invoking Success/Fail**
```php
class eeshim_jsonOutput extends eeshim_parent
{
    function run()
    {
        @ob_end_clean();
        header('Content-Type: application/json');
        http_response_code(200);

        exit(json_encode($this->getParam('content')));
    }
}

/*
    Calling:
    ee()->eeshim_model->jsonOutput(array('content' => 'mycontent'));
*/
```

Now's a good time to read more about the [[success()]] and [[fail()]] methods.