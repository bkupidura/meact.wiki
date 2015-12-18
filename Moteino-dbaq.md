Used to perform asynchronous db queries. By default there is only one query defined 'msd' - Missing Sensor Detector.

When MSD find any missing board it send data over MQTT to topic conf['mgw']+'/action'.
