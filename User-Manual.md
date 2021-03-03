# Setting Up Controller
## External Dependencies

Since we are running our daemon in a docker container, devices on which the daemon would run on will need:

- [Docker Engine](https://docs.docker.com/engine/), latest stable version.

### Windows

The easiest way to install the Docker daemon is via [Docker Desktop](https://hub.docker.com/editions/community/docker-ce-desktop-windows).
# Using Controller
## Initiating Job
the syntax for initiating a job:
<br/>
<br/>
`junknet-make [DOCKER_IMAGE] [LIST_OF_TARGETS]` 
<br/>
<br/>
A specific makefile can be specified with `-f [MAKEFILE]`. If not, make will look for makefiles _GNUmakefile_, _Makefile_, and _Makefile_, in that order.
<br/>
<br/>
[Insert ScreenShot here]
<br/>
<br/>
At this point the client will look for daemons to give sub-tasks to, send the files needed for the subtask and wait for the sub-targets to get sent back.
## Monitor Progress
After a job has been started, as sub-tasks are completed, the controller will output a single line stating that it is done.
<br/>
[Insert Screenshot here]

## Cancel Job
To cancel an ongoing job, sending a **SIGINT** to the process will suffice. The controller will notify the client to stop all communication with daemons and gracefully exit.
<br/>
<br/>
[Insert Screenshot here]

# Setting Up Daemon
# Using Daemon
## Start Daemon
To start the daemon enter : `junknetd -h [HOST-KEY] -p [PORTNUM]`

Both options are required to start the daemon.

### OPTIONS

-h, --hostKeys: Specify private SSH key file(s) to identify this server.

-p, --port: Specifies port number to listen to. Will listen to any open port when given 0.


## Stop Daemon