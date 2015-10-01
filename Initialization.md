A shim is initialized when called as a `eeshim_model` magic method. Three arguments are accepted:

```
@param  array    $params     optional
@param  closure  $onSuccess  optional
@param  closure  $onFail     optional
```

### Initialization Arguments vs. Helper Methods
`$params` must be passed in at the time of initialization. Success and Fail closures can also be defined at this time, or after initialization via helper methods.

**At Initialization**
```php
ee()->eeshim_model->myShim(
    $params, 
    function($successData)
    {
        // deal with success data
    }, 
    function($errors, $errorData)
    {
        // deal with errors
    }
);
```

**via Helper Methods**   
```php
$obj = ee()->eeshim_model->myShim($params);

$obj->setOnFail(function($errors, $errorData) 
{ 
    // deal with errors
});

$obj->run();
```