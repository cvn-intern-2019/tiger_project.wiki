# RESEARCH PASSPORTJS MIDDLEWARE

**I. WHAT "PASSPORTJS" IS:**
- Passport is authentication middleware for Node.js. Extremely flexible and modular, Passport can be unobtrusively dropped in to any Express-based web application. A comprehensive set of strategies support authentication using a username and password, Facebook, Twitter, and more.

**II. FEATURES:**
- 300+ authentication strategies
- Single sign-on with OpenID and OAuth
- Easily handle success and failure
- Supports persistent sessions
- Dynamic scope and permissions
- Pick and choose required strategies
- Implement custom strategies
- Does not mount routes in application
- Lightweight code base

**III. INSTALL:**

` npm install passport `

**IV. USING:**
- Authenticate: Authenticating requests is as simple as calling `passport.authenticate()` and specifying which strategy to employ. `authenticate()`'s function signature is standard Connect middleware, which makes it convenient to use as route middleware in Express applications.
```		
			app.post('/login',
			  passport.authenticate('local'),
			  function(req, res) {
				// If this function gets called, authentication was successful.
				// `req.user` contains the authenticated user.
				res.redirect('/users/' + req.user.username);
			  });
```
By default, if authentication fails, Passport will respond with a 401 Unauthorized status, and any additional route handlers will not be invoked. If authentication succeeds, the next handler will be invoked and the req.user property will be set to the authenticated user.
		
Alternatively, the flash message can be set specifically:

			 passport.authenticate('local', { failureFlash: 'Invalid username or password.' }); 
		
A "successFlash" option is available which flashes a "success" message when authentication succeeds.

			 passport.authenticate('local', { successFlash: 'Welcome!' }); 
		
**Note:** Using flash messages requires a `req.flash()` function. Express 2.x provided this functionality, however it was removed from Express 3.x. Use of `connect-flash` middleware is recommended to provide this functionality when using Express 3.x.
	
- Disable Sessions

After successful authentication, Passport will establish a persistent login session. This is useful for the common scenario of users accessing a web application via a browser. However, in some cases, session support is not necessary. For example, API servers typically require credentials to be supplied with each request. When this is the case, session support can be safely disabled by setting the session option to false.

			app.get('/api/users/me',
			  passport.authenticate('basic', { session: false }),
			  function(req, res) {
				res.json({ id: req.user.id, username: req.user.username });
			  });
	
- Custom Callback

If the built-in options are not sufficient for handling an authentication request, a custom callback can be provided to allow the application to handle success or failure.
		
			app.get('/login', function(req, res, next) {
			  passport.authenticate('local', function(err, user, info) {
				if (err) { return next(err); }
				if (!user) { return res.redirect('/login'); }
				req.logIn(user, function(err) {
				  if (err) { return next(err); }
				  return res.redirect('/users/' + user.username);
				});
			  })(req, res, next);
			});
	
- Configure: Three pieces need to be configured to use Passport for authentication:
  - Strategies:

	Passport uses what are termed strategies to authenticate requests.

	Before asking Passport to authenticate a request, the strategy (or strategies) used by an application must be configured.

	Strategies, and their configuration, are supplied via the `use()` function. For example, the following uses the `LocalStrategy` for username/password authentication.
	
				var passport = require('passport')
				  , LocalStrategy = require('passport-local').Strategy;

				passport.use(new LocalStrategy(
				  function(username, password, done) {
					User.findOne({ username: username }, function (err, user) {
					  if (err) { return done(err); }
					  if (!user) {
						return done(null, false, { message: 'Incorrect username.' });
					  }
					  if (!user.validPassword(password)) {
						return done(null, false, { message: 'Incorrect password.' });
					  }
					  return done(null, user);
					});
				  }
				));
			
  - Verify Callback: 

Strategies require what is known as a verify callback. The purpose of a verify callback is to find the user that possesses a set of credentials.

When Passport authenticates a request, it parses the credentials contained in the request. It then invokes the verify callback with those credentials as arguments, in this case `username` and `password`. If the credentials are valid, the verify callback invokes `done` to supply Passport with the user that authenticated.

				return done(null, user);
 		
If the credentials are not valid (for example, if the password is incorrect), `done` should be invoked with `false` instead of a user to indicate an authentication failure.

				return done(null, false);

An additional info message can be supplied to indicate the reason for the failure. This is useful for displaying a flash message prompting the user to try again.

				return done(null, false, { message: 'Incorrect password.' });
			
Finally, if an exception occurred while verifying the credentials (for example, if the database is not available), `done` should be invoked with an error, in conventional Node style.

				return done(err);
		
  - Middleware

	In a Connect or Express-based application, `passport.initialize()` middleware is required to initialize Passport. If your application uses persistent login sessions,`passport.session()` middleware must also be used.

				var session = require("express-session"),
					bodyParser = require("body-parser");

				app.use(express.static("public"));
				app.use(session({ secret: "cats" }));
				app.use(bodyParser.urlencoded({ extended: false }));
				app.use(passport.initialize());
				app.use(passport.session());
		
  - Sessions

	In a typical web application, the credentials used to authenticate a user will only be transmitted during the login request. If authentication succeeds, a session will be established and maintained via a cookie set in the user's browser.

	Each subsequent request will not contain credentials, but rather the unique cookie that identifies the session. In order to support login sessions, Passport will serialize and deserialize user instances to and from the session.
```
				passport.serializeUser(function(user, done) {
				  done(null, user.id);
				});

				passport.deserializeUser(function(id, done) {
				  User.findById(id, function(err, user) {
					done(err, user);
				  });
				});
```		

**V. REFERENCES:**
- Index: http://www.passportjs.org/