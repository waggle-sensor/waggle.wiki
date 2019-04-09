# Guide to the Repos

The Waggle code base consists of a number of different repos. This document is intended to
provide an overview of how all of these them together.

## Beehive Stack

The beehive stack makes up the server side code. It consists primarily of Docker containers and a set of tools for exporting our datasets.

### [beehive-server](https://github.com/waggle-sensor/beehive-server)

Container code and tools for all the main services on the server side.

## Node Stack

The node stack makes up all the node which gets collectively deployed to nodes. It's broken up into a few repos which are deployed to the node controller and edge processor devices.

### [core](https://github.com/waggle-sensor/core)

Code common to node controller and edge processor.

### [nodecontroller](https://github.com/waggle-sensor/nodecontroller)

Code specific to node controller - in particular, code related to managing connectivity and data movement in the node.

### [edge_processor](https://github.com/waggle-sensor/edge_processor)

Code specific to edge processor - in particular, code related to image and audio processing.

### [wagman](https://github.com/waggle-sensor/wagman)

Firmware and tools for the Wagman - our custom device for monitoring and keeping the node alive.

### [sensors](https://github.com/waggle-sensor/sensors)

Firmware and tools for the Coresense - our custom sensor board used to collect a wide-variety of environmental data.
