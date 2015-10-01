We can process our shim results in a few different ways. We can pass all our arguments (params, success closure, failure closure) to our "constructor" and just let it run, performing any other actions inside the anonymous closure functions. When doing so causes scoping issues (because the anonymous functions do not run in the calling scope,) we can access the resulting data through helper methods. 

```php
// file: ./third_party/eeshim/shims/checkLength.php
class eeshim_checkLengths extends eeshim_parent
{
    function run()
    {
        $errors = $tooShort = array();

        // iterate through our items, checking their lengths
        foreach($this->params('someItems') as $item)
        {
            if(strlen($item) < $this->getParam('minLength'))
            {
                $errors[] = sprintf('"%s" is too short', $item);
                $tooShort[] = $item;
            }

            if(!empty($errors))
                return $this->fail($errors, $toShort);

            return $this->success();
        }
    }
}
```

### No Callbacks: Access Results via Helper Methods
```php
// somewhere inside some add-on
function myModuleFunction()
{
    ee()->load->model('eeshim_model');

    $items = array('short', 'alsoshort', 'agoodlength');

    $shimObj = ee()->eeshim_model->checkLengths($items);

    $shimObj->run();

    if($shimObj->hasErrors())
        return 'The following errors occurred: ' . implode(',', $this->getErrors());
}
```

### Closures as Arguments: Invoked Immediately
```php
// somewhere inside some add-on
function myModuleFunction()
{
    ee()->load->model('eeshim_model');

    $items = array('short', 'alsoshort', 'agoodlength');

    return ee()->eeshim_model->checkLengths(
        $items, 
        function($successData)
        {
            return NULL;
        },
        function($errors, $shortItems)
        {
            return sprintf(
                'The following errors occurred: %s.', 
                implode(', ', $errors)
            );
        }
    )->run();
}
```

Both implementation examples above would return the same string `The following errors occurred: "short" is too short, "alsoshort" is too short.` The first maintains the scope throughout, whereas the second executes anonymously inside the closure and returns the error string. 