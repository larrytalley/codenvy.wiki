## Introduction

[NOAA Fisheries Alaska Region](https://alaskafisheries.noaa.gov/) is considering using [Codenvy ](https://codenvy.com/) as a part of our development tooling.

As a proof-of-concept we are building a small project with multiple parts so that we can see a number of Codenvy features in operation.

## POC Overview
This proof-of-concept (POC) is a system in miniature with a web user interface provided via [Vaadin](https://vaadin.com/home) and a services layer using [Google Protocol Buffers](https://developers.google.com/protocol-buffers/) and [Kerberos](http://web.mit.edu/kerberos/) and [Apache Active MQ](http://activemq.apache.org/).

The POC will demonstrate that multiple component parts can be developed independently and that Codenvy (with Docker and Compose under-the-hood) can orchestrate development/testing at a component level or a complete system level.