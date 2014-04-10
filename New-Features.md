### Collection of new Features for future improvements:

**for ARE / architecture**:
* Timing information for singnals and events (centralized service ?)
* Structured / complex data types for channels (arrays / media streams ?)
* accessibility of property values via ASAPI
* more flexibily for ports (add ports on demand)
* Thread safety: Ensure that a plugin developer does not have to consider thread synchronisation explicitly: Ensure thread synchronisation between dataReceived/eventReceived/setRuntimeProperty/start/stop,....
*) ARE Properties/Model properties should be usable within Model property values. This way "environment variables" could be defined on one place and used on many others. e.g. Default_Camera_To_Use
*) Testframework for plugins: Write plugin that uses JUnit test cases and is connected to other plugins (inputs/outputs, events,...). The test cases should be able to be scripted. A test runner should automatically run all test cases and generate a protocol.

**for ACS/editor**
* labelling for events (alias names)
* multi layer grouping (hierarchy of groups)
* labelling of sub-sections of the design (documentation of functionality)