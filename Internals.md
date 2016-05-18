### Status
Python dict used to synchronize service status. It is synchronized between services via MQTT.

Every service can update status with MQTT topic 'mgmt/status'

Default value:

    {
     'mgw': 1,
     'msd': 1,
     'srl': 1,
     'armed': 1,
     'fence': 1
    }

All services use status (ex. status['mgw']) to check if service is enabled. If service is disabled (service_name in status has value 0), service will wait without performing any kind of action.

Status can be used also to synchronize any kind of data between services. By default MGW stores 'armed' status inside.

All updates to 'mgmt/status' should be send with retain=True, or by dedicated function mqttThread.publish_status().

When you send status update via publish_status, message to 'mgmt/status' will be send with new status. Also message to 'mgw/action' will be send with status key which was changed.

    {
      'sensor_type': 'status_armed',
      'sensor_data': '1',
      'board_id': 'fence'
    }

### MQTT
MQTT based services subscribes to different topics based on own config.

Service will subscribe to all topics specified inside conf['mqtt']['subscribe']. You can use MQTT wildcards (#, +) there.

All other topics will be used to send data over MQTT.

    "mqtt": {
      "server": "localhost",
      "subscribe": {
         "mgmt/status": "mgmt/status",
         "mgw/action": "mgw/action",
         "dbsm/metric": "dbsm/metric"
       },
       "mgmt/status": "mgmt/status",
       "mgw/action": "mgw/action"
    }

'mgmt/status'
This topic is used by all MGW services to sync 'status'
