Used to perform asynchronous db queries. MGW is 'event driven' so there is no way to detect ex. one board goes offline (no event is generated when you shutdown board).

DBAQ allows to write custom SQL queries which will be executed every N seconds.

By default there is only one query defined 'msd' - Missing Sensor Detector.

When MSD find any missing board it send data over MQTT to topic conf['mgw']+'/action'.
