## Router Basics

Routing is handled through a simple `__call` translation to find the appropriate object. Standard and as traditional as can be. For example, consider an ExpressionEngine module with a template tag called `my_template_tag`. Using a Module object like the below:

```php
class Your_addon extends Module
{
    protected $route_namespace = 'Namespace\For\Your\Controllers';
}
```

would be Routed to `Namespace\For\Your\Controllers\Tag\MyTemplateTag`. And this is the case for 90% of use-cases. Everything gets magically translated to the proper object. Again. Standard. Traditional. Nothing really fancy here. Basically:

```php
if(!method_exists($method)) {
   return Namespace\For\Your\Controllers\Tag\MyTemplateTag->process();
}
```

But the Control Panel Router is different. 

### Control Panel Routing

