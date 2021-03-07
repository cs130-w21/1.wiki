# Setting Up
Clone our repository at https://github.com/cs130-w21/1.git.

Run `npm install junknet` to get the required dependencies.

## External Dependencies

Since we are running our daemon in a docker container, devices on which the daemon would run on will need:

- [Docker Engine](https://docs.docker.com/engine/), latest stable version.
 
### Windows

The easiest way to install the Docker daemon is via [Docker Desktop](https://hub.docker.com/editions/community/docker-ce-desktop-windows).
# Using Controller
## Initiating Job
### SYNTAX

`npx junknet-make [DOCKER_IMAGE] [LIST_OF_TARGETS]...`

### DESCRIPTION

Distributes the work of creating the list of targets based on the Makefile to available daemons on the local network in parallel.

### OPTIONS

-f : Specify a Makefile. If not given, make will look for makefiles _GNUmakefile_, _Makefile_, and _Makefile_, in that order.

[[images/junknet-make-image.PNG]]

## Monitor Progress
After a job has been started, as sub-tasks are completed, the controller will output a single line stating that it is done.

[Insert Screenshot here]

## Cancel Job
To cancel an ongoing job, sending a **SIGINT** to the process will suffice. The controller will notify the client to stop all communication with daemons and gracefully exit.

![junknet-make-cancel](images/junknet-make-cancel.PNG)

# Using Daemon
## Start Daemon
To start the daemon enter : `npx junknetd -h [HOST-KEY] -p [PORTNUM]`

Both options are required to start the daemon.

### OPTIONS

-h, --hostKeys: Specify private SSH key file(s) to identify this server.

-p, --port: Specifies port number to listen to. Will listen to any open port when given 0.

[Insert Screenshot here]

## Stop Daemon
To cancel an ongoing job, similar to the controller, sending a **SIGINT** to the process will suffice. 

### Notes about Makefiles

* We support Makefiles as defined by [POSIX](https://pubs.opengroup.org/onlinepubs/009695399/utilities/make.html#tag_04_84_13_03)
