# Setting Up Controller

## Initiating Job
The general usage follows the following syntax:<br/>
`junknet [DOCKER_IMAGE] [LIST_OF_TARGETS]` <br/>
A specific makefile can be specified with `-f [MAKEFILE]`. If not, make will look for makefiles **GNUmakefile**, **Makefile**, and **Makefile**, in that order.<br/>
[Insert ScreenShot here]

## Monitor Progress
After a job has been started, as sub-tasks are completed, the controller will output a single line stating that it is done.<br/>
[Insert Screenshot here]

## Cancel Job
To cancel an ongoing job, use [Ctrl] + [C]. The controller will notify the client to stop all communication with daemons and gracefully exit.<br/>
[Insert Screenshot here]

# Setting Up Daemon

## Start Daemon

## Stop Daemon