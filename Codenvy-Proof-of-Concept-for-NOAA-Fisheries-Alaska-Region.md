## Introduction

NOAA Fisheries Alaska Region is considering using Codenvy as a part of our development tooling.

As a proof-of-concept we are building a small project with multiple parts so that we can see a number of Codenvy features in operation.

## POC Overview
This proof-of-concept (POC) is a system in miniature with a web user interface provided via [Vaadin](https://vaadin.com/home)and a services layer using Google protocol buffers and Kerberos and Apache MessageQ.

The POC will demonstrate that multiple component parts can be developed independently and that Codenvy (with Docker and Compose under-the-hood) can orchestrate development/testing at a component level or a complete system level.