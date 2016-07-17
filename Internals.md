### Status
Python dict used to synchronize service status between all Meact services. It is synchronized between services via MQTT.

Every service can update status with MQTT topic 'mgmt/status/STATUS_NAME'

All services use status (ex. mgmt/status/executor) to check if service is enabled. If service is disabled (value 0), service will wait without performing any kind of action.

All updates to 'mgmt/status' should be send with retain=True, or by dedicated function mqttThread.publish_status().

When you send status update via publish_status, message to 'mgmt/status' will be send with new status.

### MQTT
MQTT based services subscribes to different topics based on own config.

Service will subscribe to all topics specified inside conf['mqtt']['subscribe']. You can use MQTT wildcards (#, +) there.

All other topics will be used to send data over MQTT.

    mqtt:
      server: "localhost"
      topic:
        subscribe:
          mgmt/status: "mgmt/status/#"
          executor/metric: "executor/metric/+/+"
        mgmt/status: "mgmt/status"

'mgmt/status'
This topic is used by all Meact services to sync 'status'

### dbsm/metric vs. executor/metric
Both MQTT topics have same format:

    dbsm/metric/voltage/rasberry
    executor/metric/voltage/rasberry

DBSM service listen only on dbsm/metric

Executor service listen on dbsm/metric and executor/metric

Main difference is that DBSM will save metric to DB, Executor only perform action.

So in default configuration (when DBSM service is running), metrics send to dbsm/metric will be saved to DB and action will be performed. Metrics send to executor/metric will trigger only action execution without saving to DB.

### Data validation
Each data loaded by Meact services (from MQTT or config files) are validated against [JSON schema](https://github.com/bkupidura/meact/blob/master/meact/utils/schemas.py).