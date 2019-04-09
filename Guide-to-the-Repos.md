# Guide to the Repos

The Waggle codebase is composed of a number of different repos. This document is intended to
provide an understanding of how all of this fits together.

## Main Components

Most of the software falls under one of the following categories:

* Beehive Stack
* Node Stack
* Hardware and Sensors
* Data Tools

### Beehive Stack

* [Beehive Server](https://github.com/waggle-sensor/beehive-server). Container code and tools for all the main services on the server side.

### Node Stack

The node stack is broken up into a few repos which are deployed to the node controller and edge processor devices.

* [Core](https://github.com/waggle-sensor/core). Code common to node controller and edge processor.
* [Node Controller](https://github.com/waggle-sensor/nodecontroller). Code specific to node controller - in particular, code related to managing connectivity and data movement in the node.
* [Edge Processor](https://github.com/waggle-sensor/edge_processor). Code specific to edge processor - in particular, code related to image and audio processing.
