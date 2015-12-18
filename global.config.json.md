Global.config.json is global configuration file. Each MGW service has own global.config.json

### mqtt
Each service which use MQTT must have defined 'mqtt' dict in global.config.json

    "mqtt": {
      "server": "localhost",
      "topic": {
        "mgmt": "mgmt",
        "mgw": "mgw",
        "srl": "srl"
      }
    }

### logging
Each service can define basic logging configuration via 'logging' dict.

    "logging": {
      "level": 20,
      "file": "/tmp/service.log"
    }

If 'level' is missing, default value is '20' (INFO).

If 'file' is missing, all logs will be print to STDOUT.