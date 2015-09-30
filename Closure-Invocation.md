We can process our shim results in a few different ways. We can pass all our arguments (params, success closure, failure closure) to our "constructor" and just let it run, performing any other actions inside the anonymous closure functions. When doing so causes scoping issues (because the anonymous functions do not run in the calling scope,) we can access the resulting data through helper methods. 

Shim: checkLengths
```php
// file: ./shims/checkLength.php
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
```

### No Success/Fail Closures: Access Results via Helper Methods
Scenario: check the length of an array of items, and deal with errors if any occur.
```php
// somewhere inside some add-on
function myModuleFunction()
{
    ee()->load->model('eeshim_model');

    $items = array('short', 'alsoshort', 'agoodlength');

    $shimObj = ee()->eeshim_model->checkLengths($items);

    $shimObj->run();

    if($shimObj->hasErrors())
    {
        $errors = $this->getErrors();

        // do something with errors
    }
```
Here the closures are invoked in the course of processing when `run()` is called. The success/error data that are passed to the closures are sitting in our object at this point waiting to be accessed with [[getSuccessData()]], [[getErrors()]], or [[getErrorData()]].

### Closures as Arguments: Invoked Immediately
```php
// somewhere inside some add-on
function myModuleFunction()
{
    ee()->load->model('eeshim_model');

    $items = array('short', 'alsoshort', 'agoodlength');

    $checkResult = ee()->eeshim_model->checkLengths(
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

    // $checkResult = "The following errors occurred: "short" is too short, "alsoshort" is too short.
}
```

### Closures Defined via Helper Methods: Invoked Immediately
The automatic invocation of the closures can also be accomplished by defining the closures with method calls as opposed to passing in anonymous functions to the "constructor." By using definition through 