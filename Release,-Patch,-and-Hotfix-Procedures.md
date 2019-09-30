These are tentative procedures and still subject to change

# Major Releases
    *todo*

# Patches
Patches for a cloudscheduler release should start by creating a dev branch off of the currently running release. Code changes should be committed and tested on this branch using the pre-production server (dev2). Once they are ready for production make a pull request on the current stable branch where they are able to be reviewed and approved by the rest of the group. Once they are approved and merged we can create a new minor version tag and update production accordingly.

# Hotfixes
Hotfixes are very small patches (typically one or a few lines of code) required to ensure the production system keeps running without a major loss of jobs. When appropriate these changes may be applied directly to the production system but should then follow the same procedure as a patch to keep the current production branch up to date and maintain a history of the reasons for the changes.



The only thing that this should change from our current procedures is to add pull requests for post-production changes to the current production branches. This should allow the interested user to be in touch with the most recent code changes and provide a final screening for any potential errors being introduced.