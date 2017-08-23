# Message Types

We distinguish between a few different kinds of messages on beehive, each which
have their own endpoint exchanges on beehive. These are currently: sensor data,
logs, image data, system metrics.

## Sensor Data Messages

Sensor data enters beehive through the `data-pipeline-in` exchange. In addition to the
message body, a sensor data message comes with the following properties:

* app_id: String which identifies the source plugin of the form `name:version(:instance)?`
* type: Plugin specific parameter, for example temperature or person count.
* timestamp: UTC timestamp in milliseconds.
* reply_to: Node ID.
* content_type: A data type identifier. Currently one of s (string), i (int), f (float), b (binary), j (json).
This was intended to be used for doing optimized serialization for data transfer.
* routing_key: String which identifies the source plugin of the form `name:version`.

## Sensor Data Workers

For each sensor data plugin, there's a corresponding beehive worker which may
do some post-processing or decoding to a piece of sensor data.

Sensor data messages are eventually sent to the `plugins-in` exchange with
the routing key mentioned in the previous section. Workers each have their
own queue to `plugins-in` bound using that routing key. For example, a worker
for `coresense:3` will be bound to `plugins-in` using the match `coresense:3`.

After post processing a message, it will be output with similar (check this)
headers as before but with a JSON body  consisting of all the extracted parameters
by the worker. These messages are sent to the `plugins-out` exchange.

## System Metric Messages

System metrics enter beehive through the `metrics` exchange. These are tightly
structured JSON documents intended to be fed into the Elasticsearch pipeline
for analysis, monitoring and visualization.
