Moteino-srl read data from serial port and send it to MQTT.

SRL expect on serial input in format:

    [BOARD_ID][METRIC_NAME:METRIC_VALUE]
    [10][voltage:3.3]
    [board10][voltage:3.3]

Moteino code compatible with MGW can be found at https://github.com/bkupidura/moteino

All metrics gathered by SRL will be send over MQTT to topic conf['dbsm']+'/metric'

SRL will handle all data send to topic conf['srl']+'/write'. Data from MQTT will be send to serial without any processing.

This can be used to ping gateway:

    mosquitto_pub -t 'srl/write' -m '1:1'