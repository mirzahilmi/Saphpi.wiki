## Routing
Every Saphpi `publix/index.php` always have a variable which contain the app object itself. You can make Saphpi app by using `new` keyword like object instantiation in general. ie,
```php
$app = new Application();
```  

Saphpi register all its routes through Application Router. ie,
```php
$app->router()->get('/hello', function () {
    return 'Hello Saphpi';
});
```
This will create an endpoint of `/hello` in our app  

Currently there is 5 HTTP Request method supported which is `GET`, `POST`, `PUT`, `PATCH` and `DELETE`. You can use each of it by specifying each route with the corresponding HTTP Request method that you want. ie,
```php
$app->router()->patch('/update', function () {
    Application::response()->redirect('/hello');
});
```  

An endpoint specification accept 2 argument which is the path where that endpoint belongs i mention earlier, and the second argument is the handler. A Handler can be a string, closure / anonymous function or an Array  

**String**  
When you specify a string value as the handler, it should be the name of a view. ie,  
`form.sapi.php`
```html
...
<form action="" method="POST">
    ...
    <button type="submit">Submit</button>
</form>
``` 
`index.php`
```php
$app->router()->get('/hello', 'form');
```
Notice that i only use the view name without the file extension of `.sapi.php`  

**Closure / Anonymous Function**  
A Closure also could be used as the handler, it can return a string that will be rendered to the client or anything else you want. ie,
```php
$app->router()->get('/about', function () {
    return Application::view()->renderView('about'); 
    // return a string version of a rendered page to the client
});
```  

**Array**  
Finally an array type which is a special type of argument that used to call a method within a Controller. The first element should be the Controller class and the second element is the method which you want to be called. ie,
```php
$app->router()->get('/hello', [AuthController::class, 'signUp']);
```  

## Controller
Instead of defining all of your request handling logic as closures in your index files, you may wish to organize this behavior using "controller" classes. Controllers can group related request handling logic into a single class. For example, a UserController class might handle all incoming requests related to users, including showing, creating, updating, and deleting users. By default, controllers are stored in the `controllers/` directory.  

To quickly generate a new controller, you may run the `create controller` Moo command. By default, all of the controllers for your application are stored in the `controllers/` directory.
```shell
php moo create controller AuthController
```  

Let's take a look at an example of a basic controller. A controller may have any number of public methods which will respond to incoming HTTP requests:
```php
<?php
namespace Saphpi\Models;

use Saphpi\Core\Model;
use Saphpi\Core\Request;

class AuthController extends Model {
    public function signUp() {
        return $this->render('app>signup');
    }

    public function handleSignUp(Request $request) {
        $payload = $request->getBody();
        ...
        $this->redirect('/home');
    }
}
```

## Request
Every request sent to the php web server would be formed into an object which contain these attribute:
| Attribute | Description | Example |
| - | - | - |
| Path | Currently accessed endpoint | $request->getPath() |
| Method | HTTP Request Method performed by client | $request->getMethod() |
| Body | HTTP Request Header/Body sent by client | $request->getBody() |

A request object can be accessed through Application static property. ie,
```php
Application::request();
```

Another convenient way to access current request object is through specifying it as function argument in a Controller method. ie,
```php
public function store(Request $request) {
    $payload = $request->getBody();
}
```

## Response
Response class are used to sent response back to client (duh). It has 2 useful method that can be used:
| Method | Description | Example |
| - | - | - |
| setHttpStatus() | Set current response stream HTTP status code | $response->setHttpStatus(200) |
| redirect() | Redirect client to a specified path | $response->redirect('home') |

Response is also an object which can be accessed through Application class. ie,
```php
Application::response()->redirect('dashboard');
```
