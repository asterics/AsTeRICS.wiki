# Specification of the AsTeRICS webserver document root

This specification defines the paths/subpaths of the webserver document root, which is located at the [ARE/data/webserver/](https://github.com/asterics/AsTeRICS/tree/master/bin/ARE/data/webservice) subfolder of an AsTeRICS installation.
The goal is to prevent current or future namespace collisions between AsTeRICS web functionalities. Not all of the documented subpaths are already implemented.

## Security considerations
Currently the AsTeRICS web functionality does not provide authentication and authorization functionality. There is no support for SSL encryption through https either. These requirements are planned for future releases. The parentheses in the [Subpath definitions](https://github.com/asterics/AsTeRICS/wiki/AsTeRICS-webserver-document-root-specification/#subpath-definitions) describe permission requirements for the respective path.

## Subpath definitions

* **/, /index.html**: Landing page of the webserver. This URL provides some general informations about AsTeRICS and should link to the WebACS, REST demos and model demos. Can be overridden in case of an APE project. (*readonly*)
* **rest/**: This is the base path of the [REST interface](https://github.com/asterics/AsTeRICS/blob/master/Documentation/REST_API.pdf).
(*read, write*)
* **ws/**: This is the base path of the websocket functionality. *(read, write)*
* **images/**: Images needed in web pages. *(readonly)*
* **WebACS/**: Base URL of the webbased AsTeRICS Configuration Suite [(WebACS)](https://github.com/asterics/WebACS) (*read, write*)
* **help/**: Base URL of AsTeRICS help system, see [#45](https://github.com/asterics/AsTeRICS/issues/45). (*readonly*)
* **componentCollections/**: Reserved for providing various component collections describing the set of plugins available on this ARE installation. (*readonly*)
* **data/**: Reserved for providing access to the [ARE/data](https://github.com/asterics/AsTeRICS/tree/master/bin/ARE/data/) folder containing model data files, plugin config files, plugin images,... (*read, write*)
* **models/**: Reserved for providing access to [ARE/models](https://github.com/asterics/AsTeRICS/tree/master/bin/ARE/models/). (*read, write*)
* **modelSettings/**: Reserved for static or dynamic wizards / settings dialogs targeted for end users (users with disabilities or care takers, personal assistents, occupational therapists,...) (*readonly*)
* **AsTeRICS-Ergo**/: Reserved for the [AsTeRICS Ergo](https://github.com/asterics/AsTeRICS-Ergo) wizard based web application. (*read, write*)
* **CCCSD**/: Reserved for the Clinician/Consumer Custom Solution Development environment [(CCCSD)](https://github.com/asterics/CCCSD) (*read, write*)
* **webapps**/: Reserved for other web applications. Could be used to extend web functionality by plugins or optional web applications. (*read, write*)

