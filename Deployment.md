# ActiveWorkflow Deployment

## Deployment with Docker

You can deploy ActiveWorkflow to a platform that uses docker containers by creating an ActiveWorkflow image.

*Note: currently there is no official ActiveWorkflow image, but this may change soon.*

### Requirements

To build, use, or try out a docker image you would need `docker` (and `docker-compose` if you plan to run docker images locally for testing). If you are on a Mac see [Install Docker Desktop on Mac](https://docs.docker.com/docker-for-mac/install/). On Linux please use your package manager, or follow this [docker installation guide](https://docs.docker.com/install/overview/). To install docker-compose please see [Install Docker Compose](https://docs.docker.com/compose/install/). 

### Building the Image

You can build a docker image for deployment by running:

```sh
make build-image
```

This creates an image named `local/active_workflow`.
