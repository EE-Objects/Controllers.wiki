## Getting Started

Just like with Module and Control Panel routing, you have to extend your ExpressionEngine Addon file to use the cooresponding EE Objects Controller Base route. In this case, that'll be `EeObjects\Controllers\Extension`.

You'll also have to add a new property to your Extension called `$route_namespace` which is the namespace for route objects.

### Update Extension File

```php
use EeObjects\Controllers\Extension;

class Your_addon_ext extends Extension
{
    protected $route_namespace = 'Namespace\For\Your\Controllers';
}
```

#### About `$route_namespace`

Note that `$route_namespace` isn't directly one to one. EE Objects Controller does some magic to keep things compartmentalized.  Using the below example, the namespace used to locate your Route objects would be `Namespace\For\Your\Controllers\Extensions\Routes`.

### Create Route

