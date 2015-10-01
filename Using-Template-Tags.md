The `eeshim` module tag can be used to access a shim. The "method" part of the tag defines which shim to call. To call the `myShim` shim, you would use the tag `{exp:eeshim:myShim}`

**Parameters**   
Since the underlying shim code is custom, you can determine what parameters are available at the template level. For instance, your shim could take the parameters through the tag, or parse out the `tagdata` (the content between opening and closing EE template tags) and use that for processing. Any parameters on the template tag will be available inside the shim through [[getParam()]], just as if they were passed in as the first argument at [[Initialization]].

```php
// ./third_party/eeshim/shims/formatName.php

class eeshim_formatName extends eeshim_parent
{
    function run()
    {
        return trim(sprintf(
            '%s %s %s %s',
            $this->getParam('prefix'),
            $this->getParam('first'),
            $this->getParam('last'),
            $this->getParam('suffix')
        ));
    }
}
```

Assuming the above shim, the following two executions are equivalent. 

```
{!-- in some template --}
{exp:eeshim:formatName 
    first="Jonathan" 
    last="Kelly" 
    prefix="Mr." 
    suffix=""
}
```

```php
// in some Add-On
echo ee()->eeshim_model->formatName(
    array('first' => 'Jonathan', 'last' => 'Kelly', 'prefix' => 'Mr.')
)->run();
```