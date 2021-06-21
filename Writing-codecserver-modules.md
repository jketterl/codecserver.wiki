Codecserver comes with a C++ API that allows developers to add support for new codecs by simply registering additional drivers and devices. This page describes the basic structure and the classes involved in the interaction.

# The registry

The registry is the central means of coordination when it comes to serving client requests. It keeps a list of the available drivers and devices.

The one basic interaction that any module has to initiate to announce its presence is to call `Registry::registerDriver()`. All other interaction will be initiated by the codecserver itself, so all you have to do is to implement the methods of the `Driver`, `Device` and `Session` classes.

# The `Driver` class

Your module should extend this class and flesh it out according to the properties of your Codec.

## `getIdentifier()`

This method must return a string that uniquely identifies your driver. This string can be used to configure your driver by placing a `[driver:${identifier}]` section in the configuration, and it is used to resolve the `type=${identifier}` lines of the respective device config sections.

## `scanForDevices()`

You can optionally implement this method if your driver is capable of automatically detecting devices at start-up time. This method will be called upon driver registration. It may return an empty vector. The default implementation is unconditionally returning an empty vector.

## `buildFromCVOnfiguration()`

This method should build a new `Device` instance from the configuration it is passed. It can return `nullptr` if the configuration is not appropriate or contains errors.

## `configure()`

This method should can optionally receive driver-wide configuration, if present in the configuration file. The default implementation is to ignore the configuration.