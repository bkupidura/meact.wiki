Gateway handle MQTT traffic on topics:

    conf['mgw']+'/metric' - perform action
    conf['mgw']+'/action' - perform action

Gateway to handle metrics/actions use Queue with priorities. Every sensor_type can have different priority. Lowest priority will be handled first.

If priority is missing from sensors.config.json, default value is 500.

Gateway expect on MQTT input in format: {"board_id": "BOARD_ID", "sensor_type": "SENSOR_TYPE", "sensor_data": "SENSOR_DATA"}

    {"board_id": "10", "sensor_type": "voltage", "sensor_data": "1"}

Gateway can handle process signals:

    SIGUSR1 - reload sensors_config
    SIGUSR2 - reload boards_map