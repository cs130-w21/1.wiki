# Requirements

## Client to Daemon (request)
* Job identifier (unique)
* Name of Docker image
* Name of the Makefile target to build
* Contents of `Makefile`
* Input files needed for the target
* Human-readable metadata
  * Name of the job

## Daemon to Client (replies)
* Job identifier (echoed)
* Current job status
  * In progress (heartbeat)
  * Failed to execute, with cause
  * Finished with return code
* Output files produced by the target
* `stdout` and `stdin`