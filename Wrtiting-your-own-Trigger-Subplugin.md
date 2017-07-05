## Required code ##

Each trigger subplugin has to include some boilerplate code in order to work.

### db files ##

In the following code segments `<yourtrigger>` has to be replaced by the name of your subplugin!

Create an **install.php** like:

    use tool_cleanupcourses\manager\trigger_manager;

    defined('MOODLE_INTERNAL') || die();

    function xmldb_cleanupcoursestrigger_<yourtrigger>_install() {
        trigger_manager::register('<yourtrigger>');
    }

Create an **uninstall.php** like:

    use tool_cleanupcourses\manager\trigger_manager;

    defined('MOODLE_INTERNAL') || die();

    function xmldb_cleanupcoursestrigger_<yourtrigger>_uninstall() {
        trigger_manager::deregister('<yourtrigger>');
    }

