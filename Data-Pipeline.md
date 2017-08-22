# Data Pipeline

## Overview

The backbone of our current data pipeline is RabbitMQ.

## Sensor Data

Sensor data enters beehive through the `data-pipeline-in` exchange. In addition to the
message body, a sensor data message comes with the following properties:

* app_id: String which identifies the source plugin of the form `name:version(:instance)?`
* type: Plugin specific parameter, for example temperature or person count.
* timestamp: UTC timestamp in milliseconds.
* reply_to: Node ID.
* content_type: A data type identifier. Currently one of s (string), i (int), f (float), b (binary), j (json).
This was intended to be used for doing optimized serialization for data transfer.
* routing_key: Same as app_id. Used to decide how messages should be routed in RabbitMQ.
