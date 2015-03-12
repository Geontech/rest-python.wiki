The purpose of this guide is to provide a general context for client-side application efforts.  Besides gaining familiarity with JavaScript and AngularJS, this document is not intended to be __the__ API definition since at this time none exists from those who developed and released any of these examples on which our repository was spawned.  Instead, consider this document a combination _best guess_ married with what we know from our own development.

> **NOTE:** Remember you can crawl the RESTful model's JSON-formatted structures by pointing your browser to `http://your_host:your_port/redhawk/rest`.  Then index into the URL using what you know to be unique (Domain names, Device IDs, etc.).  It generally follows an `list->id->attribute->list->...` format.  This can often prove a useful reminder that your component's properties are actually a list of objects rather than a dictionary (using their unique IDs), for example.

# The Basic Example

A (very) basic example of a client-side app is provided at `client/examples/basic`.  To use it, link or copy the `basic` directory into `apps` and run `bower install` from `apps/basic`.  You can then point your browser to `http://host:port/apps/basic` to view this (extremely trivial) example.  If everything has gone well, it will simply be a white page stating: _Connected to: <some domain name>_.

Perhaps the best __Step One__ moment is creating and declaring the app in AngularJS.  In `js/app.js` we declare a module with our application name, `ExampleApp`.  This name is also referenced in the `index.html` line 67 using the `ng-app="ExampleApp"` attribute directive.  Within that `<div>` container is a view marked with the `ng-view` attribute directive -- this is where AngularJS be effectively running your app.

Back in the `ExampleApp` module at line 6, you see a `.config` for the `$routeProvider`.  This is how AngularJS is instructed to select which of the view templates to draw in the `ng-view`.  In this case, we only have the one (painfully trivial) view found in `views/example.html`.  When the app loads, if no other path is present, it will redirect into this default view using the specified controller instance.

Since the controller is also declared within this module, it is not called out in the module's own dependencies (lines 2-4).  Its definition can be seen starting at line 16 with a dependency list including `$scope`, `user`, and `Redhawk`.  The first provides access to the scope of the example view (i.e., what items to expose to one another between the HTML and your JavaScript, JS, controller).  The second is a common design pattern found between the `rtl-demo-client` and `admin-console`.  The third, `Redhawk`, is a simple service which provides a view of which domains are available and then instantiating them (`getDomain`).  

So in this example, we let `user` find the first domain ID, and have `Redhawk` get its `RedhawkDomain` factory representation for us as soon as that happens (`$scope.$watch`).  The other `$scope.$watch` monitors the Domain's `RedhawkEventChannel` which at this time only supports the `ODM_Channel`.  Bring a Device Manager on/offline.  A bulleted list will begin to populate with the messages.

# Google Maps Example

Following the same train of thought as the [Basic Example](#The-Basic-Example), the Google Maps example imports the AngularJS `ngMap` wrapper and projects any `GenericGPS`-compatible Redhawk Devices against it.  If you understand the layout of the Basic Example, this example will seem fairly complex by comparison.

Like the Basic Example, the primary controller, `GMapExampleController`, watches the `user.domain` and connects to the first REDHAWK Domain it can find.  Then it creates a `RedhawkEventChannel` to tap incoming messages from the ODM and IDM Channels.  These are monitored for `DEVICE_MANAGER` entrances and `DEVICE` departures.  Note the 2-second delay observed from the time the event fires to when the controller makes REST requests for those announcements (`js/app.js`, lines 68-84).  

The time is somewhat arbitrarily chosen and is ultimately for allowing the Python back-end to _catch up_ to the event announcements.  Your results will vary; making this a globally configurable `.value()` may not be a bad idea if your system is large or contains many networked resources.

Next, it watches for the first valid reference to the Domain's `deviceManagers` map occurs and lazily scans for any Device that can be represented by the `GenericGPS` factory (`js/app.js`, lines 101-109).  After this first pass, all updates are event-driven using the aforementioned `RedhawkEventChannel`.

## Google Maps

The AngularJS Google Maps wrapper has some interesting quirks and will not replace the actual Google Maps implementation (according to the developer).  Despite the quirks though, it is quite an wrapper to use.

The `map` attribute on the controller scope is filled with various fields and options which are defined [here](http://angular-ui.github.io/angular-google-maps/#!/api) and [here](https://developers.google.com/maps/documentation/javascript/).  The former is the API reference for ngMap and the latter is for Google Maps itself.  It takes a little bit of both to get this example to work.

The ngMap interface primarily describes these simple structures on `map`, like the `markers` list and the `api` handle, which allow one to easily insert more elements into the UI by marrying them to the HTML wrapper elements (`views/example.html` lines 23-28 for markers vs. 11-20 for a pop-up window).  The Google Maps API reference on the other hand helps flesh out the various options for each element and provides a way to create useful structures (`js/app.js` lines 188, 192-194).

One of the first lessons learned is to ensure the view container for the map has both width and height (the latter must be explicitly stated).  See `css/site.css` lines 4-7 for example, and note the column width (Bootstrap CSS) specified in `views/example.html` on line 3.  These ensure the map spans the full width of the container and is 600 pixels tall.

# Frontend Tuner Interface Example

The `client/examples/fei-tuner` example showcases a series of custom controllers and directives to build a control panel for manipulating any FEI Tuner-capable Devices found in a Domain.  Like the Basic and Google Maps examples, this example has a single main controller driving the view (`FeiTunerController`).  It also includes an example Bootstrap modal view for creating allocations (driven by a separate controller).  Finally, it also shows an alternative method (compared to the Google Maps example) for capturing events to maintain the client-side model by wrapping the `RedhawkDomain` with a factory extension which sniffs out the FEI Tuner devices in the system.  

The amount of code for what sounds like such an innocuous task may look a little heavy-handed, but this was really meant to be a fairly feature-complete example of using these restful interface additions (allocation, etc.).  That said, if the Google Maps example makes sense, this should straight forward as well.

# redhawk-services.js

This file is the definitive base module, named `RedhawkServices`, of what your application should be extending.  It provides the `Redhawk` service for fetching a `RedhawkDomain` (or its extensions, by name) using `getDomain` and defines those various base factories like `RedhawkDeviceManager`.

Generally speaking, the main factory entities all share a common design pattern as discussed [here](https://github.com/Geontech/rest-python/wiki/Modularizing-with-Factories).  The high-level anatomy lesson though is that whatever structure you see returned from `/redhawk/rest` results in properties on the factory.  These properties are not necessarily up-to-date immediately which is why every factory has a `$promise` property.  Promises are how AngularJS handles asynchronous operation:

    obj.$promise.then(function(result) { /* success */}, function(result) { /* fail */ });

Constantly polling this object and occasionally not getting what you expect is...

> Insert pun about empty promises here...

This is why every factory exposes at least one method: `_updateFinished`.  This method is called every time the factory reloads its model from the server (i.e., RESTful, polling updates).  From that method one can generate and maintain convenience properties to simplify UI development, or perform other tasks...other than calling `_reload` on it to begin the cycle again.  No, bad scientist.

Moreover all of the `get<Factory>` methods on `Redhawk` and `RedhawkDomain` that provide access to the factories have an optional last string argument called `factoryName`.  Using this name, one can spawn application-specific factories to more conveniently represent the system to the UI.  Again, see [here](https://github.com/Geontech/rest-python/wiki/Modularizing-with-Factories) for a run-down of the process.

## RedhawkDomain

Wait...Why would you want to extend the Redhawk Domain factory?  

Chiefly, if you wish to tap ODM Channel event messages coming across the web socket to more easily update your UI.  In addition to `_updateFinished`, this factory also exposes `on_connect` and `on_msg` functions.  Implementing `on_msg` with a method prepared to receive JSON-formatted event messages will give you access to the associated channel.

This factory also exposes the top-level constructors callbacks, for example, `getDeviceManager`.  Like the `Redhawk.getDomain` method, passing a final argument, `factoryName`, allows you to spawn your own extensions of those entities.

> **NOTE:** The `Redhawk` service and `RedhawkDomain` factories are written to cache objects you create by their unique IDs _plus_ the factory name.   Therefore you **can** `Redhawk.getDomain('REDHAWK_DEV', 'UnicornMonitor')` followed by `Redhawk.getDomain('REDHAWK_DEV')` and expect to get the both the default `RedhawkDomain` and `UnicornMonitor` representations of the same Domain resource.

# redhawk-config-service.js

This service exposes some simple methods that map back to the `/redhawk/rest/<yadda>` handlers and socket interfaces in the Tornado server.  Some have arguments, others do not.  Compare each to those handlers found in `/rest` and it becomes plain how these are integrated.  A HTTP GET results in a call to a request handler's `get` method, etc.  Very straight-forward.

# Other Useful Elements

With a growing knowledge of AngularJS, the above should be enough to help the community get oriented with what is a fairly robust, and simple web-based UI client framework.  One of the great layout tools, Twitter Bootstrap, is available for AngularJS and is included in the basic example.  See [here](http://angular-ui.github.io/bootstrap/) and [here](http://getbootstrap.com/) for some great overviews on how to integrate some great features to save your team time on creating gorgeous layouts.

> **NOTE:** The documentation at `getbootstrap.com` may not apply to the AngularJS version; the two are out-of-date from one another slightly.