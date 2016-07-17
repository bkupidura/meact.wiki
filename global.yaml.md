global.yaml is global configuration file. Each Meact service has own section in global.yaml

### mqtt
Each service which use MQTT must have defined 'mqtt' in global.yaml

    mqtt:
      server: "localhost",
      topic:
        subscribe:
          mgmt/status: "mgmt/status/#"
        mgmt/status: "mgmt/status"

### logging
Each service can define basic logging configuration via 'logging'.

    logging:
      level: 20
      formatter: "%(name)s - %(message)s"

If 'level' is missing, default value is '20' (INFO).

If 'file' is missing, all logs will be print to STDOUT.

If 'formatter' is missing, default value is '%(asctime)s - %(levelname)s - %(name)s - %(message)s'