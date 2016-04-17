DBSM handle MQTT traffic on topics:

    conf['dbsm']+'/metric' - save metric to DB
    conf['mgw']+'/action' - perform action

DBSM is designed to save metrics from MQTT to DB. conf['dbsm'] should be set to the same topic as conf['mgw'].

DBSM expect on MQTT input in format: {"board_id": "BOARD_ID", "sensor_type": "SENSOR_TYPE", "sensor_data": "SENSOR_DATA"}

    {"board_id": "10", "sensor_type": "voltage", "sensor_data": "1"}
