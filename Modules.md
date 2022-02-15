## Getting Started

Just like with Extension and Control Panel routing, you have to extend your ExpressionEngine Addon file to use the corresponding EE Objects Controller Base route. In this case, that'll be `EeObjects\Controllers\Module`.

You'll also have to add a new property to your Module called `$route_namespace` which is the namespace for route objects.

> Note that since a Module file is responsible for both Actions and Template Tags within ExpressionEngine, the handling of Module routes is split into both `Tag` and `Action` route objects. 

### Update Module File

```php
use EeObjects\Controllers\Module;

class Your_addon_ext extends Module
{
    protected $route_namespace = 'Namespace\For\Your\Controllers';
}
```

#### About `$route_namespace`

Note that `$route_namespace` isn't directly one to one. EE Objects Controller does some magic to keep things compartmentalized.  Using the below example, the namespace used to locate your Route objects would be `Namespace\For\Your\Controllers\Action|Tag\Routes`.

### Create Tag Routes

```php
namespace EeObjects\Addon\Controllers\Module\Routes;

use EeObjects\Controllers\Tag\AbstractRoute;

class TemplatePostParse extends AbstractRoute
{
    public function process(): string
    {
        //magic
    }
}
```

### Create Action Routes

```php
namespace EeObjects\Addon\Controllers\Module\Routes;

use EeObjects\Controllers\Action\AbstractRoute;

class AnotherAction extends AbstractRoute
{
    public function process(): string
    {
        //magic
    }
}
```