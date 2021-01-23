# Stuff the client needs to send to daemon
* Job identifier (unique #)
* Name of docker image
* Name of the target to build
* Makefile
* Tarball of project files (or as an optimization, input files needed for just that target)
* Human readable metadata
  * Name of the job

# Stuff the daemon needs to send back
* Job identifier (unique #)
* Job status
  * succeeded, return status
  * failed, failure codes
  * still in progress (heartbeat)
* Tarball of output files from the target execution
* Stdout and stderr