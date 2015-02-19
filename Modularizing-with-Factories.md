The `client` path has been added to include modified versions of the base services used in the original admin-console.  These changes include unifying locations of path data (`redhawk-config/redhawk-config-service.js`), modularizing REDHAWK elements into individual factories (`redhawk-services.js`), and adding FronteEnd Interface support (among others) to Devices (`redhawk-rest/redhawk-rest-service.js`).  All of these changes required other tweaks down in the server-side code including `fei.py` as described on the main page of this repo.

## Extending a Factory

Extending one of the `redhawk-services.js` factories (e.g., `RedhawkDevice`) involves a few steps:

1. Declare your extended factory in a module
2. Extend the base factory: 
    1. Map new to base
    2. Extend it with new properties and methods
3. Override base functions on the `prototype`
4. Return the newly extended factory

In code, extending the `RedhawkDevice` would be similar to this:

    // Some module declared above
      // (1)
      .factory('ExtendedDevice', ['RedhawkDevice', 
         function (RedhawkDevice) {
            // (2)
            var ExtendedDevice = function(){ 
                var self = this;
                RedhawkDevice.apply(self, arguments);

                self.someNewProperty = [];
                self.someNewMethod = function(anArgument) {
                    // Do something with it
                }
            }
            ExtendedDevice.prototype = Object.create(RedhawkDevice.prototype);
            ExtendedDevice.prototype.constructor = ExtendedDevice;

            // Handy API method on all factories: Domain, DeviceManager, Device, Waveform, Component,
            // which is called every time the base factory updates (_reload, etc.).
            // (3)
            ExtendedDevice.prototype._updateFinished = function() {
                // Finish setting up your custom interfaces from ExtendedDevice... above.
            }

            // (4)
            return ExtendedDevice;
         }])

## A Working Example:

See [GenericGPS](https://gist.github.com/btgoodwin/c3e4248bdd0ee969c78d).

In some other entity, it can be created using a similar method to the getting a regular `RedhawkDevice` from the `Redhawk` service:

    var domain = Redhawk.getDomain('REDHAWK_DEV');
    var gps = domain.getDevice(someDeviceId, theManagerId, 'GenericGPS');

> **NOTE:** This implementation looks for a property structure: `position: { 'position::latitude': 0.0, 'position::longitude': 0.0 }`.  If this property is found, the factory sets isMovable to `true` indicating one can use the `setPosition` method to move the GPS via `configure`.  This is useful if you have a `dummy demo` -type of GPS Device purely for mocking up your UI. 