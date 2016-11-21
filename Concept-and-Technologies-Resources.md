This is our first project using [Codenvy](https://codenvy.com/), [Eclipse Che](http://www.eclipse.org/che/), [Docker](https://www.docker.com/), [Apache Active MessageQ](http://activemq.apache.org/), [Google Protocol Buffers](https://developers.google.com/protocol-buffers/) and [Vaadin](https://vaadin.com/home).

Because we are newbies some of the resources that seem vital to us may seem elementary to you. 

[Docker Docs](https://docs.docker.com/)

Example: I had a lot of trouble understanding that when I added a layer atop someone else's image, the Dockerfile execution wasn't running as root, because the parent image had set the context to a non-root user.
[Docker Image Author Guidance](http://www.projectatomic.io/docs/docker-image-author-guidance/)

It is important to understand Docker images:

[Working with Docker Images](https://docs.docker.com/engine/tutorials/dockerimages/)

[Best practices for writing Dockerfiles](https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/)

Codenvy uses [Docker compose functionality](https://docker.github.io/compose/compose-file/) to configure/link simultaneous Docker instances, e.g., UI and services.

[Derik Chamorro's Common Dockerfile Mistakes](https://developer.atlassian.com/blog/2016/06/common-dockerfile-mistakes/)

[DZone 10 Practical Tips for Day-to-day Docker Usage](https://dzone.com/articles/10-practical-docker-tips-for-day-to-day-docker-usa)