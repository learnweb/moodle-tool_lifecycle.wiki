The core tool_lifecycle plugin offers a set of manager classes that provide helpful API functions, which can be used by all subplugins to store and query settings and process data or influence processes.

The following manager classes are supposed to be used by subplugins:

* [[Backup Manager|Backup-Manager]]: Creating and loading backups.
* [[Delayed Courses Manager|Delayed-Courses-Manager]]: Delaying courses and querying existing delays.
* [[Process Data Manager|Process-Data-Manager]]: Management of process data. This can be arbitrary data that a subplugin wants to store in the context of a process.
* [[Process Manager|Process-Manager]]: Querying the state of a process.
* [[Settings Manager|Settings-Manager]]: Querying the settings of a subplugin instance.
* [[Step Manager|Step-Manager]]: Retrieving the step object.
* [[Trigger Manager|Trigger-Manager]]: Retrieving the trigger object.