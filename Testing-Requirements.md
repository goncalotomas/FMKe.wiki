FMKe has several testing mechanisms. Most of them use Erlang tools such as `dialyzer` or `xref`, but the more intricate integration tests assume that you have Docker installed locally. Moreover, the process running the test suites will attempt to create several instances, so permissions need to be given to 

## Installing Docker
Please consult the [official installation documentation](https://docs.docker.com/install/) for your platform.

### Linux/UNIX Additional Step
The test suites are not expected to run with administrative purposes, so be sure that your user is added to the `docker` group. See [this page](https://askubuntu.com/questions/477551/how-can-i-use-docker-without-sudo) for additional information.