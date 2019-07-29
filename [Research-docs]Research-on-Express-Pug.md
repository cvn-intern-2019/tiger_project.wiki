## What is express?
> Express is a minimal and flexible Node.js web application framework that provides a robust set of features for web and mobile applications.

## Handling request

app.METHOD(path,handler)

app: instance of express

post: request method(`get()`,`post()`,`put()`,`delete()`),...

path: describe the url this route will handle. It could be string or regex pattern

## Middleware
> Middleware functions are functions that have access to the request object (req), the response object (res), and the next function in the application’s request-response cycle. The next function is a function in the Express router which, when invoked, executes the middleware succeeding the current middleware.


### Application middleware: this middleware will be run on any request to server.
To regist application middleware, on the app.js

```
//application middleware
var log = (req,res,next)=>{
  console.log(Date.now());
  next();
}

//use
app.use(log);
```

### Route middleware: this middleware will be run on a specified route group.
To regist route middleware:

```
//application middleware
var logForIndex = (req,res,next)=>{
  console.log("application middleware");
  next();
}

//regist middleware
router.use(logForIndex);
```

### Error handling middleware: to handle error with request. 
To notify the server that this is error handling middleware, you need to pass 4 object as parameter (error,req,res,next())

Error handling middleware must be called after all other app.use() and routes calls. Meanwhile, this is the last middleware in the request handling process!

An example:

```
// error handler
app.use(function(err, req, res, next) {
  // set locals, only providing error in development
  res.locals.message = err.message;
  res.locals.error = req.app.get('env') === 'development' ? err : {};

  // render the error page
  res.status(err.status || 500);
  res.render('error');
});
```
### Built-in middleware:middlewares that are already available in express. 
### Third party middleware

## Serving static files
You can use the express.static middleware to serve static files, including your images, CSS and JavaScript.

```
//serving static files
app.use(express.static(path.join(__dirname, 'public')));
```

## Rendering data
Template engines (referred to as "view engines" by Express) allow you to specify the structure of an output document in a template, using placeholders for data that will be filled in when a page is generated.
To set view engine & set view folder.
```
// view engine setup
app.set('views', path.join(__dirname, 'views'));
app.set('view engine', 'pug');

```
*Pug: pug is a template engine. 
With pug we can specify the structure of an document.
```
<--! layout.pug-->
doctype html
html
  head
    title= title
    link(rel='stylesheet', href='/stylesheets/style.css')
  body
    block content

```
extend another document

```
extends layout
```
re-specify a block
```
block content
  h1= title
  p users #{id} are listed here
```
## References
https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs
https://expressjs.com







