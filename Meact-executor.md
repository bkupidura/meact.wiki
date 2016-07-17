Executor handle MQTT traffic on topics:

    conf['executor/metric'] - perform action
    conf['dbsm/metric'] - perform action

Executor to handle metrics/actions use Queue with priorities. Every sensor_type can have different priority. Lowest priority will be handled first.

If priority is missing from sensors.yaml, default value is 500.

Executor expect on MQTT input in format: {"board_id": "BOARD_ID", "sensor_type": "SENSOR_TYPE", "sensor_data": "SENSOR_DATA"}

    {"board_id": "10", "sensor_type": "voltage", "sensor_data": "1"}