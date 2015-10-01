> _NOTE: Helper methods are inherited from the parent class. No need to create them in your shim class._

```
@param string $name
@return mixed 
protected function getParam($name)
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