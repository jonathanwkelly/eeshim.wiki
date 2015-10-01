```
@param   string  $name
@return  mixed 
@access  protected
```

```php
// ./third_party/eeshim/shims/myShim.php
class eeshim_myShim extends eeshim_parent
{
    public function run()
    {
        $name = $this->getParam('name');
    }
}
```

```php
ee()->eeshim_model->myShim(array('name' => 'Jonathan Kelly'))->run();
```