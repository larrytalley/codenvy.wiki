This is our first project using Codenvy, Eclipse Che, Docker, Apache MessageQ, Google Protocol Buffers and Vaadin.

[Docker Docs](https://docs.docker.com/)

Some of the resources that seem vital to us may seem elementary to you. 

Example: I had a lot of trouble understanding that when I added a layer atop someone else's image, the Dockerfile execution wasn't running as root, because the parent image had set the context to a non-root user.
[Docker Image Author Guidance](http://www.projectatomic.io/docs/docker-image-author-guidance/)

It is important to understand Docker images:

[Working with Docker Images](https://docs.docker.com/engine/tutorials/dockerimages/)

[Best practices for writing Dockerfiles](https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/)

Codenvy uses Docker compose functionality to configure/link simultaneous Docker instances, e.g., UI and services.
[Docker Compose file reference](https://docker.github.io/compose/compose-file/)