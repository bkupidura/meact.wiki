Meact is 'event driven', but some external hardware/software is not able to report directly to Meact.

Meact-feeder is able to perform regular requests to external endpoints.

Currently supported methods for data gathering:
* sql_query - execute SQL query on external server
* http_json - perform HTTP request to external service

To parse output data from feeds, we use [JQ](https://stedolan.github.io/jq/).

After executing feed, data is transformed with JQ and send over MQTT to 'mqtt_topic'.