## Release notes:

* Fixes multiple submissions. If user has already a workspace in the desired collection, this workspace is reused if user choose to "start a new submission" (except if user has special unrestricted submission right)/
* Fixes "new submission" button beahvior. Button is always enabled if user has rights to submit in, at least, one collection. Each 
* Fixes exportation feature for workflow item (bibsys/DSpace#180)
* Fixes JWT short lived token secret to solve HTTP-104-Unauthorized random error when downloading a bitstream. Now each backend containers share the same secret (no longer randomly generated)
* Fix Cataretro french form (removes required abstract, keywords)
* Removes thumbnail (always empty) from detail & technical page
* Removes duplicate field from export (fedora.pid)
* Allows admin to "unassign" a workflow thesis
