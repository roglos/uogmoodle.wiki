INITIAL CLONE OF MOODLE
=======================
cd /path/to/your/webroot
git clone https://github.com/moodle/moodle.git  //Use the https version to prevent port blocking
cd moodle
git branch -a
git branch --track MOODLE_31_STABLE origin/MOODLE_31_STABLE
git checkout MOODLE_31_STABLE