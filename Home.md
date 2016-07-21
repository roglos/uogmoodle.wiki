## Welcome to the uogmoodle wiki!

These pages are intended to document the installation, upgrade and development of Moodle at UoG.

The attached repositories will include any code used that is not in a public repository elsewhere in order to be able to manage the total codebase through github - exceptions to this will be fully documented, but may include commercially provided plugins, or developments which are specific to UoG and contain sections which cannot be publically released.

Moodle core code, and plugins released through github are not forked here, they are pulled from their original source. Should any plugins require further development or customisation they should be forked at that point and a local repository created for UoG specific edits (bug fixes or other suggested code changes to community released versions should be pushed back to the original repo.

**NOTE: ** As a standard policy - there will be NO changes to Moodle core code except in the case of bug-fix or security patches that are known to be included in the next stable release of Moodle core. ie. NO changes that would impact on upgrading processes.

**NOTE 2: ** Github is not being used directly on the server. This github repository and code links should be used to manage the codebase on a development server or localhost setup. Once that code is tested, then it can be migrated to the test servers and from there to live servers. Do not forget to check 'hidden files' as the .git folder should be removed from any live versions of the codebase.
