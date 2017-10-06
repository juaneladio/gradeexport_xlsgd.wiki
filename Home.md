Welcome to the gradeexport_xlsgd wiki!

Know issues:

This is a patched version of the Moodle Plugin. So, there is deprecated code used here. This is the list of PHP Notices that should be fixed before we can use the plugin without doubts:

PHP Notice:  Grade export plugin needs updating to support one step exports.
<ul style="text-align: left" data-rel="backtrace">
<li>line 38 of /grade/export/grade_export_form.php: call to debugging()</li>
<li>line 204 of /lib/formslib.php: call to grade_export_form->definition()</li>
<li>line 43 of /grade/export/xlsgd/index.php: call to moodleform->__construct()</li>
</ul> in lib/weblib.php on line 3110, referer: grade/export/xlsgd/index.php

PHP Notice:  Undefined index: multipledisplaytypes in grade/export/grade_export_form.php on line 122, referer: grade/export/xlsgd/index.php

PHP Notice:  Grade export plugin needs updating to support one step exports.
<ul style="text-align: left" data-rel="backtrace">
<li>line 38 of /grade/export/grade_export_form.php: call to debugging()</li>
<li>line 204 of /lib/formslib.php: call to grade_export_form->definition()</li>
<li>line 43 of /grade/export/xlsgd/index.php: call to moodleform->__construct()</li>
</ul> in lib/weblib.php on line 3110, referer: grade/export/xlsgd/index.php?id=COURSEID

PHP Notice:  Undefined index: multipledisplaytypes in grade/export/grade_export_form.php on line 122, referer: grade/export/xlsgd/index.php?id=COURSEID

PHP Notice:  Undefined index: multipledisplaytypes in grade/export/grade_export_form.php on line 216, referer: grade/export/xlsgd/index.php?id=COURSEID

PHP Notice:  Many argument constructor for class "grade_export" is deprecated. Call the 3 argument version instead.
<ul style="text-align: left" data-rel="backtrace">
<li>line 104 of /grade/export/lib.php: call to debugging()</li>
<li>line ? of unknownfile: call to grade_export->deprecated_constructor()</li>
<li>line 75 of /grade/export/lib.php: call to call_user_func_array()</li>
<li>line 55 of /grade/export/xlsgd/index.php: call to grade_export->__construct()</li>
</ul> in lib/weblib.php on line 3110, referer: grade/export/xlsgd/index.php?id=COURSEID

PHP Notice:  function grade_export::print_continue is deprecated.
<ul style="text-align: left" data-rel="backtrace">
<li>line 442 of /grade/export/lib.php: call to debugging()</li>
<li>line 59 of /grade/export/xlsgd/index.php: call to grade_export->print_continue()</li>
</ul> in lib/weblib.php on line 3110, referer: grade/export/xlsgd/index.php?id=COURSEID

PHP Notice:  Many argument constructor for class "grade_export" is deprecated. Call the 3 argument version instead.
<ul style="text-align: left" data-rel="backtrace">
<li>line 104 of /grade/export/lib.php: call to debugging()</li>
<li>line ? of unknownfile: call to grade_export->deprecated_constructor()</li>
<li>line 75 of /grade/export/lib.php: call to call_user_func_array()</li>
<li>line 50 of /grade/export/xlsgd/export.php: call to grade_export->__construct()</li>
</ul> in lib/weblib.php on line 3110, referer: grade/export/xlsgd/index.php