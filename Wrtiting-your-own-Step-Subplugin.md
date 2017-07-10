Each step subplugin needs some files in order to work. There are some features of the API, which are optional. In the following you will find a description of all available features. The minimal requirements for a working step subplugin are:
* [lang file](#lang-file)
* [lip.php](#lib.php) with the functions:
   * `process_course(...)`
   * `get_subpluginname(...)`
* [version.php](#version.php)

### lang file ###

Create a file **lang/en/cleanupcoursesstep_<yourstep>.php** containing at least:

    $string['pluginname'] = '...';

### lib.php ###

This file contains the logic of your step. It contains a class which extends the **base** interface, specifying the available API functions. The header of this file should look like:

    namespace tool_cleanupcourses\step;
    use tool_cleanupcourses\response\step_response;
    defined('MOODLE_INTERNAL') || die();
    require_once(__DIR__ . '/../lib.php');

    class <yourstep> implements libbase {

Then, the function `check_course($course)` has to be implemented. $course represents the returned object of a `get_course($id)` call. The function can return one of three possible results:
* `return trigger_response::next()`: This return value tells the core API that the trigger does not want to launch the deprovision process for this course. The API proceeds with asking the next trigger subplugin.
* `return trigger_response::exclude()`: This return value tells the core API that this course should be excluded from the deprovision process for this course. This is no permanent exclusion. Thus, the trigger plugin is asked every time if this exclusion has changed.
* `return trigger_response::trigger()`: This return value tells the core API that the deprovision process for this course should be started.

### version.php ###

The *version.php* should contain at least the following values:

    defined('MOODLE_INTERNAL') || die;

    $plugin->version  = 2017050901;
    $plugin->component = 'cleanupcoursesstep_<yourtrigger>';

