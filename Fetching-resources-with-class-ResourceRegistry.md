Here you will find information on how to use class ResourceRegistry, which is a central repository that must be used to fetch resource URIs from within plugins and the whole ARE.

Documentation is still very poor, but in between please check 
* the source code documentation of [class ResourceRegistry](https://github.com/asterics/AsTeRICS/blob/master/ARE/middleware/src/main/java/eu/asterics/mw/services/ResourceRegistry.java#L53)
* the [unit test](https://github.com/asterics/AsTeRICS/blob/master/ARE/middleware/src/test/java/eu/asterics/mw/services/TestResourceRegistry.java) showing usage examples.

# Introduction

Main benefits
* Abstraction of ARE folder structure: So if folder structure changes models are not affected.
* Centralized dealing with platform specific problems (```\```, ```/```, conversion between URI encoded path and file path,...)
* Dealing with relative and absolute file paths.
* By using URI syntax for describing the path of a resource, resources can be of different protocol types (file, http, ...)
* Centralized implementation of searching strategies for resources, e.g. Search in user home directory first and if not found search in ARE installation directory. (not supported yet)
* Configurable base URIs depending on resource type (not supported yet)

# Example 1 - Getting resource URI

# Example 2 - Getting resource content
# Example 3 - Storing resource content

