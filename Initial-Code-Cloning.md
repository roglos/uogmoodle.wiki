## INITIAL CLONE OF MOODLE AND PLUGINS

    cd /path/to/your/webroot
    git clone https://github.com/moodle/moodle.git moodle
    cd moodle
    git branch -a
    git branch --track MOODLE_31_STABLE origin/MOODLE_31_STABLE
    git checkout MOODLE_31_STABLE

    git clone https://github.com/xAPI-vle/moodle-logstore_xapi.git admin/tool/log/store/xapi

    git clone https://github.com/turnitin/moodle-block_turnitin.git blocks/turnitin
    git clone https://github.com/turnitin/moodle-mod_turnitintooltwo.git mod/turnitintooltwo
    git clone https://github.com/turnitin/moodle-plagiarism_turnitin.git plagiarism/turnitin

    git clone https://github.com/gjb2048/moodle-format_grid.git course/format/grid

    git clone https://github.com/roglos/moodle-atto_helixatto.git lib/editor/atto/plugins/helixatto
    git clone https://github.com/roglos/moodle-tinymce_helixmedia.git lib/editor/tinymce/plugins/helixmedia
    git clone https://github.com/roglos/moodle-mod_helixmedia.git mod/helixmedia
    git clone https://github.com/roglos/moodle-assignsubmission_helixassign.git mod/assign/submission/helixassign

    git clone https://github.com/roglos/moodle-block_library_resources.git blocks/library_resources

    git clone https://github.com/bmbrands/theme_bootstrap.git theme/bootstrap
    git clone https://github.com/roelmann/moodle-theme_flexibase.git theme/flexibase
    git clone https://github.com/gjb2048/moodle-format_topcoll.git course/format/topcoll
    git clone https://github.com/moodlehq/moodle-local_codechecker.git local/codechecker
    git clone https://github.com/mikasmart/benchmark.git report/benchmark
    git clone https://github.com/moodleou/moodle-report_customsql.git report/customsql
    git clone https://github.com/deraadt/Moodle-block_progress.git blocks/progress
    git clone https://github.com/deraadt/moodle-block_completion_progress.git blocks/completion_progress
    git clone https://github.com/jleyva/moodle-block_configurablereports.git blocks/configurable_reports
    git clone https://github.com/lsuits/block_quickmail.git blocks/quickmail
    git clone https://github.com/marxjohnson/moodle-block_quickfindlist.git blocks/quickfindlist
    git clone https://github.com/marxjohnson/moodle-block_quickcourselist.git blocks/quickcourselist
    git clone https://github.com/roelmann/moodle-block_course_contacts.git blocks/course_contacts

