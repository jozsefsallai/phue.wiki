Phue comes with a built-in router which is very similar to [the Express router](https://www.npmjs.com/package/express), so if you're used to that, this shouldn't be an issue for you.

However, if you're not familiar with Express, this documentation should help.

## Table of Contents

1. [Controllers](#wiki-controllers)
2. [Request and Response](#wiki-request-and-response)
3. [Defining Routes](#wiki-defining-routes)
4. [Practices in Single Page Applications](#wiki-practices-in-single-page-applications)

## Controllers

Each route should have at least one controller. These controllers can be created in `./api/controllers`.

Each controller is a PHP class containing separate functions for each task/route. Each function must contain two parameters — `$request` and `$response`. You can name them whatever you like, as long as it makes sense to you and other developers :)

*Note: Support for `next()` is a planned feature.*

**Example:**

```php
<?php

class ExampleController {
  public static function get($req, $res) {
    // GET controller
  }

  public static function create($req, $res) {
    // POST controller
  }
}

?>
```

Once you've finished setting up your controller, the file is automatically included in the `./api/lib/routes.php` file, but you still need to instantiate it.

```php
$exampleController = new ExampleController();
```

Finally, you have to define the routes that use the functions from your controller.

## Request and Response

As I mentioned in the previous section, each controller function requires two parameters - `$request` and `$response`. 

`$request` is an array that contains data from client's request. The contents include:

 * **`$request['method']`** - the equivalent of `$_SERVER['REQUEST_METHOD']`
 * **`$request['headers']`** - an array of the request's HTTP headers
 * **`$request['params']`** - an array of `?key=value` pairs. In the routes, these are defined as `/foo/:bar`. On the client side, `/foo/baz` will return a key-value pair of `bar=baz`
 * **`$request['body']`** - an array that contains the `$_POST` array on POST requests, as well as the JSON body from `php://input`
 * **`$request['files']`** - the `$_FILES` array
 * **`$request['cookies']`** - the cookie values from the `$_COOKIE` array.

`$response` is a class that is used to send back a response to the client's request. It contains the following functions:

 * **`$response->send($data, $status = 200)`** - plaintext response where `$data` is the text returned to the client and `$status` is the HTTP status code (default is 200)
 * **`$response->json($data, $status = 200)`** - json response where `$data` is a uni- or multidimensional array and `$status` is the HTTP status code (default is 200)
 * **`$response->render($view, $status = 200, $data = array())`** - renders a view from the `./api/views` directory and passes a `$data` array to it. `$status` is the HTTP status code (default is 200).

**Example usage in a controller:**

```php
public static function userAccess($req, $res) {
  // GET /api/secret
  if (!$some_condition) {
    return $res->send('Access denied', 403);
  }
  return $res->send('Hi there :)');
}

public static function getById($req, $res) {
  // GET /api/entries/:id
  if (!is_numeric($req['params']['id'])) {
    return $res->json(array(
      'ok' => false,
      'error' => 'Invalid ID!'
    ));
  }

  // Retrieve the requested array

  return $res->json(array(
    'ok' => true,
    'record' => $record
  ));
}

public static function renderStatic($req, $res) {
  // GET /foo/:bar

  $data = array( 'name' => $req['params']['bar'] );

  // This will render ./api/views/static.php
  return $res->render('static', 200, $data);
}
```

## Defining Routes

All API routes need to be defined in `./api/lib/routes.php`. Once you have instantiated your controller class, you can use the functions inside of it. To declare a route, you must instantiate a `Router()` and specify the routes using this pattern:

```php
$router->method('/route', array($controllerClass, 'function'), ...);
```

where:

 * `method()` is the HTTP method in lowercase (available options: get, post, patch, put, delete)
 * `$controllerClass` is the name of the variable used to instantiate the controller for the route
 * `'function'` is the name of the function inside of the controller used for this route.

**Example:**

```php
$exampleController = new ExampleController();

$router = new Router();

$router->get('/', array($exampleController, 'get'));
$router->post('/api/entries', array($exampleController, 'create'));
```

You can also define parameters, such as:

```php
$router->get('/api/entries/:id', array($exampleController, 'getById'));
```

Visiting `/api/entries/1` in the browser will trigger the `getById()` function in the `$exampleController` class. In this scenario, the ID will be added to `$request['params']`.

```php
print($request['params']['id']); // 1
```

### The * global identifier

The router also supports the global * identifier for the routes, so specifying this at the end of your routes list:

```php
$router->get('*', array($homeController, 'index'));
```

will result in all GET requests using `HomeController::index()` as the default handler, so unless a route is explicitly specified, it will use that function.

This is a recommended practice when creating single page applications, but if you want to use the router outside a SPA, you can use this for generating 404 pages.

---

Once you're done setting up your routes, don't forget to start your router:

```php
$router->start();
```

## Practices for Single Page Applications

Phue was made to be a microframework for creating single page applications using Vue, but the router can be used outside a SPA as well. The example included in the repository shows the best routing practice for SPAs.

```php
$router->get('/', array($homeController, 'index'));

$router->get('/api/tasks', array($tasksController, 'get'));
$router->post('/api/tasks', array($tasksController, 'create'));
$router->patch('/api/tasks/:id', array($tasksController, 'update'));
$router->patch('/api/tasks/:state/:id', array($tasksController, 'changeState'));
$router->delete('/api/tasks/:id', array($tasksController, 'destroy'));

$router->get('*', array($homeController, 'index'));
```

**The code above explained:**

Since single page applications have client-side routers, we don't need to specify each and every route that we use in our Vue application. It's enough if we specify the controllers for:
 * the root (/)
 * different API endpoints
 * everything else (*)

All our explicit frontend routes are in `./ui/src/router.js`. More information about the routing process in Vue.js with VueRouter can be found [here](https://router.vuejs.org/).

`HomeController::index()` will render the `./api/views/index.php` view, which contains our build script for the single page application.
