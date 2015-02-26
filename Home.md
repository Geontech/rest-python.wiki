# Welcome to the rest-python wiki!

This modified [rest-python](http://github.com/redhawksdr/rest-python) fork has added a few server-side features as well as pulled in the more generic portions of [admin-console](http://github.com/redhawksdr/admin-console) to provide a set of client-side core for the community's benefit (found in `/client`).  

See the GeonTech's [admin-console](http://github.com/geontech/admin-console) fork for a version of the app that works with this fork of rest-python.  [Adding Apps](#Adding-Apps) covers the simplicity of installation.

A simple project template has also been provided in `/client/example`.  And finally, do view the other wiki pages to learn more about the special features that have been added, and how to use them.

## Getting Organized

The following is a general list of the layers in the framework.

| Name                             | Description                                                                                       |
|----------------------------------|---------------------------------------------------------------------------------------------------|
| Controllers/Directives/Templates | Actual UI MVC code including local route handling, etc.                                           |
| User Factories                   | Wrap and extend to provide your own meaning to elements.                                          |
| REDHAWK Factories                | A service (Redhawk) for connecting to Domains, and factories for its entities.                    |
| REST Mapping                     | Provides the HTTP behaviors and path mapping necessary for communicating with the Tornado server. |
| REST Python Tornado Server       | Provides the web service with request handlers for the REST and WebSocket interfaces.             |
| REST Request Handlers            | Translates HTTP requests into queries against the REDHAWK Rest Model                              |
| REDHAWK REST Model               | Singleton, provides a common mapping from the request handlers through to the REDHAWK Model       |
| REDHAWK Python Model             | The OSSIE Utils interface                                                                         |

Your mission, should you choose to accept it: build your client-facing user interfaces using only the top two layers.  Application development then consists of extending the existing factories to more simply represent the elements in your system (to make your life easier), and then developing the actual UI using a combination of controllers, directives, and HTML templates.

### Adding Apps

The root path of your applications can exist in the `<repo>/apps` directory and will be accessible at `http://your_host:your_port/apps/<app_name>`.  This, perhaps unwieldy-looking, path can be further simplified using services like NGINX, as was shown on the RTL LiveDVD example, but is a topic for elsewhere.

For now, dig into [Application Development](https://github.com/Geontech/rest-python/wiki/Application-Development) to further familiarize oneself with where to find interfaces and how to begin building your own applications.
