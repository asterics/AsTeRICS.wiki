# Introduction
Here you will find information on how to use class ResourceRegistry, which is a central repository that must be used to fetch and store resource URIs and contents from within plugins and the whole ARE.

The idea is to generically implement the fetching of resources to enable the same approach for the whole AsTeRICS framework. This way all plugins, services and other classes will be able to also support several URI schemes (e.g. file, http, jar,...). Furthermore base URIs can be reconfigured depending on platform specific or usecase specific requirements (e.g. readonly plugin respository hosted on a webserver). Currently only one file based repository URI (```ARE baseURI```) is supported. Later maybe the repository URIs could also be an http-URL and the plugin resources directly fetched from there.

The ```ARE baseURI``` is set to the location of the ARE.jar file by default, but can be set to another location by the method [```public void setAREBaseURI(URI areBaseURI)```](https://github.com/asterics/AsTeRICS/blob/master/ARE/middleware/src/main/java/eu/asterics/mw/services/ResourceRegistry.java#L852) programmatically.

## Main benefits of class ResourceRegistry
* Abstraction of ARE folder structure: So if folder structure changes models are not affected.
* Centralized dealing with platform specific problems (```\```, ```/```, conversion between URI encoded path and file path,...)
* Dealing with relative and absolute file paths.
* By using URI syntax for describing the path of a resource, resources can be of different protocol types (file, http, ...)
* Centralized implementation of searching strategies for resources, e.g. Search in user home directory first and if not found search in ARE installation directory. (not supported yet)
* Configurable base URIs depending on resource type (not supported yet)
* Many utility methods for checking resource existence and conversion between several types (File, String, URI,...)

## Resource types
As part of the abstraction, class ResourceRegistry provides several resource types ([RES_TYPE enum](https://github.com/asterics/AsTeRICS/blob/master/ARE/middleware/src/main/java/eu/asterics/mw/services/ResourceRegistry.java#L482)), which are then mapped to real folders (or maybe later to http-URLs depending on the supported ARE baseURI protocols).

As of AsTeRICS 3.0, these are:
* **MODEL**: Mapped to ```<ARE baseURI>/models/```
* **DATA**: Four step approach to search for a data file in either ```<ARE baseURI>/models/``` or ```<ARE baseURI>/data/``` or a subfolder of it.
* **JAR**: Mapped to ```<ARE baseURI>/```
* **PROFILE**: Mapped to ```<ARE baseURI>/profile/```
* **STORAGE**: Mapped to ```<ARE baseURI>/storage/```
* **LICENSE**: Mapped to ```<ARE baseURI>/LICENSE/```
* **IMAGE**: Mapped to ```<ARE baseURI>/images/```
* **TMP**: Mapped to ```<ARE baseURI>/tmp/```
* **WEB_DOCUMENT_ROOT**: Mapped to ```<ARE baseURI>/web/```
* **ANY**: Mapped to ```<ARE baseURI>/```

# References
* [Source code of class ResourceRegistry](https://github.com/asterics/AsTeRICS/blob/master/ARE/middleware/src/main/java/eu/asterics/mw/services/ResourceRegistry.java#L53)
* [Unit tests with usage examples](https://github.com/asterics/AsTeRICS/blob/master/ARE/middleware/src/test/java/eu/asterics/mw/services/TestResourceRegistry.java)

# Example 1 - Getting resource URI

# Example 2 - Getting resource content
# Example 3 - Storing resource content

