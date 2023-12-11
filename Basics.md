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