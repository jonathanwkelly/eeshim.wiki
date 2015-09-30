**Initialization**
The only method _required_ for your shim is `run()`.

```php
@param void
@return mixed
run()
```

Depending on what the shim is meant to do, you may or may not need to invoke the success/fail closure. For instance, if we are simply trimming content and returning, our `run()` method can return the trimmed content and we're done. For shims that use logic to determine if processing was a success or failure, we would want to invoke the `success()` or `fail()` closures at some point.