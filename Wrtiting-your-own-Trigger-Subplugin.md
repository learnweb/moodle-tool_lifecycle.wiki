To create a new trigger subplugin, start with creating a subfolder in the folder trigger. Each trigger subplugin needs some files in order to work. There are some features of the API, which are optional. In the following you will find a description of all available features. The minimal requirements for a working step subplugin are:

* [db files](#db-file)
   * db/install.php
   * db/uninstall.php
* [lang file](#lang-file)
* [lip.php](#lib.php) with the functions:
   * `check_course(...)`
* [version.php](#version.php)

### db files ###

In the following code segments `<yourtrigger>` has to be replaced by the name of your subplugin!

Create a file **db/install.php** like:

    use tool_cleanupcourses\manager\trigger_manager;

    defined('MOODLE_INTERNAL') || die();

    function xmldb_cleanupcoursestrigger_<yourtrigger>_install() {
        trigger_manager::register('<yourtrigger>');
    }

Create a file **db/uninstall.php** like:

    use tool_cleanupcourses\manager\trigger_manager;

    defined('MOODLE_INTERNAL') || die();

    function xmldb_cleanupcoursestrigger_<yourtrigger>_uninstall() {
        trigger_manager::deregister('<yourtrigger>');
    }

### lang file ###

Create a file **lang/en/cleanupcoursestrigger_<yourtrigger>.php** containing at least:

    $string['pluginname'] = '...';

### lib.php ###

This file contains the logic of your trigger. It contains a class which extends the **base** interface, specifying the available API functions. The header of this file should look like:

    namespace tool_cleanupcourses\trigger;
    use tool_cleanupcourses\response\trigger_response;
    defined('MOODLE_INTERNAL') || die();
    require_once(__DIR__ . '/../lib.php');

    class dummy implements base {

Then, the function `check_course($course)` has to be implemented. $course represents the returned object of a `get_course($id)` call. The function can return one of three possible results:
* `return trigger_response::next()`: This return value tells the core API that the trigger does not want to launch the deprovision process for this course. The API proceeds with asking the next trigger subplugin.
* `return trigger_response::exclude()`: This return value tells the core API that this course should be excluded from the deprovision process for this course. This is no permanent exclusion. Thus, the trigger plugin is asked every time if this exclusion has changed.
* `return trigger_response::trigger()`: This return value tells the core API that the deprovision process for this course should be started.

### version.php ###

The *version.php* should contain at least the following values:

    defined('MOODLE_INTERNAL') || die;

    $plugin->version  = 2017050901;
    $plugin->component = 'cleanupcoursestrigger_<yourtrigger>';

