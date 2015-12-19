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

If in config['mqtt']['topic'] 'service_name' is defined service will subscribe automatically to:

SERVICE_NAME/# - '#' is wildcard for all levels of hierarchy

    "mqtt": {
      "server": "localhost",
      "topic": {
        "mgw": "mgw"
      }
    }

MGW (gateway) service will subscribe to topic 'mgw/#'.

If in config['mqtt']['topic'] 'mgmt' is defined, service will subscribe automatically to:

'mgmt/status'
This topic is used by all MGW services to sync 'status'

    "mqtt": {
      "server": "localhost", 
      "topic": {
        "mgw": "mgw",
        "mgmt": "mgmt"
      }
    }

MGW (gateway) service will subscribe to topic 'mgw/#' and 'mgmt/status'.

If any service need (A) to communicate with other service (B) via MQTT, you should put 'B' topic name inside 'topic.