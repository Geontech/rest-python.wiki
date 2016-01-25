# Welcome to the rest-python wiki!

This modified [rest-python](http://github.com/redhawksdr/rest-python) fork has added several server-side features.  The more extensive API documentation can be found [here](https://geontech.github.io/rest-python).  

The previous version is still available under the v1.0 tag; it was the starting point for several things and included the client-side interface within it that was originally a distant fork of [admin-console](http://github.com/geontech/admin-console).  However rest-python can work with whatever client interface the user wishes as long as they follow the API, as published above.  Therefore the client side interface framework and examples have moved to a new project: [Angular-REDHAWK](https://github.com/geontech/angular-redhawk).  It will be released shortly.

## Getting Organized

The following is a general list of the layers in the framework.

| Name                             | Description                                                                                       |
|----------------------------------|---------------------------------------------------------------------------------------------------|
| REST Python Tornado Server       | Provides the web service with request handlers for the REST and WebSocket interfaces.             |
| REST Request Handlers            | Translates HTTP requests into queries against the REDHAWK Rest Model                              |
| REDHAWK REST Model               | Singleton, provides a common mapping from the request handlers through to the REDHAWK Model       |
| REDHAWK Python Model             | The OSSIE Utils interface                                                                         |

