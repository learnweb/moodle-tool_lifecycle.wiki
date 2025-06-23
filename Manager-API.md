The core tool_lifecycle plugin offers a set of manager classes that provide helpful API functions, which can be used by all subplugins to store and query settings and process data or influence processes.

The following manager classes are supposed to be used by subplugins:

* [Backup Manager](https://github.com/learnweb/moodle-tool_lifecycle/blob/main/classes/local/manager/backup_manager.php): Creating and loading backups
* [Delayed Courses Manager](https://github.com/learnweb/moodle-tool_lifecycle/blob/main/classes/local/manager/delayed_courses_manager.php): Delaying courses and querying existing delays
* [Interaction Manager](https://github.com/learnweb/moodle-tool_lifecycle/blob/main/classes/local/manager/interaction_manager.php): Manages interactions with users
* [Lib Manager](https://github.com/learnweb/moodle-tool_lifecycle/blob/main/classes/local/manager/lib_manager.php): Manager to retrive the lib of each subplugin
* [Process Data Manager](https://github.com/learnweb/moodle-tool_lifecycle/blob/main/classes/local/manager/process_data_manager.php): Management of process data. This can be arbitrary data that a subplugin wants to store in the context of a process.
* [Process Manager](https://github.com/learnweb/moodle-tool_lifecycle/blob/main/classes/local/manager/process_manager.php): Querying the state of a process
* [Settings Manager](https://github.com/learnweb/moodle-tool_lifecycle/blob/main/classes/local/manager/settings_manager.php): Querying the settings of a subplugin instance
* [Step Manager](https://github.com/learnweb/moodle-tool_lifecycle/blob/main/classes/local/manager/step_manager.php): Retrieving the step object.
* [Trigger Manager](https://github.com/learnweb/moodle-tool_lifecycle/blob/main/classes/local/manager/trigger_manager.php): Retrieving the trigger object
* [Workflow Manager](https://github.com/learnweb/moodle-tool_lifecycle/blob/main/classes/local/manager/workflow_manager.php): Manager for Life Cycle Workflows