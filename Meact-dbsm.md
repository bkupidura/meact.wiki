DBSM handle MQTT traffic on topics:

    conf['dbsm/metric'] - save metric to DB

DBSM is designed to save metrics from MQTT to DB.

DBSM expect data in MQTT TOPIC in format: dbsm/metric/SENSOR_TYPE/BOARD_ID

    dbsm/metric/voltage/rasberry
