## Routing
Every Saphpi `publix/index.php` always have a variable which contain the app object itself. You can make Saphpi app by using `new` keyword like object instantiation in general. ie,
```php
$app = new Application();
```

***

Saphpi register all its routes through Application Router. ie,
```php
$app->router()->get('/hello', function () {
    return 'Hello Saphpi';
});
```
This will create an endpoint of `/hello` in our app  

***

Currently there is 5 HTTP Request method supported which is `GET`, `POST`, `PUT`, `PATCH` and `DELETE`. You can use each of it by specifying each route with the corresponding HTTP Request method that you want. ie,
```php
$app->router()->patch('/update', function () {
    return Application::response()->redirect('/hello');
});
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

***

Another convenient way to access current request object is through specifying it in a Controller method. ie,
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
