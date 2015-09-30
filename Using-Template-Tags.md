The `eeshim` module is always called to access a particular shim. The "method" part of the tag defines which shim to call. To call the `myShim` shim, use the tag `{exp:eeshim:myShim}`

**Parameters**   
Since the underlying shim code is custom, you can determine the usage at the template level. For instance, your shim could take the parameters through the tag, or parse out the `tagdata` (the content between opening and closing EE template tags) and use that for processing. Any parameters on the template tag will be available inside the shim by calling `$this->getParam('paramName')`

```php
// file third_party/eeshim/shims/formatName.php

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
/*  tag usage:
    {exp:eeshim:formatName 
        first="Jonathan" 
        last="Kelly" 
        prefix="Mr." 
        suffix=""
    }
*/
```
