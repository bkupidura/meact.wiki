### MGW
Originaly MGW was designed to handle metrics reported by Moteino boards (http://lowpowerlab.com/moteino/).

Now MGW can handle metrics reported by any kind of software/hardware. Main MGW task is to get metric from external stuff, write it to DB and perform various action.

How to feed MGW:
* via serial port
* via HTTP API
* via MQTT

MGW contains a few sub services:
* Gateway - main daemon, resposible for executing actions
* DBSM - db save metric daemon, responsible for saving metrics in DB
* SRL - serial daemon, responsible for reading metrics from serial and sending to gateway
* DBAQ - db asyncrhonous query, responsible for query DB
* API - JSON API to talk to other services via MQTT/query DB
* Fence - script which handle 'armed' status (it use external geofancing api to make a decision)

### Hardware
* Moteino boards (+FTDI adapter to upload board code)
* Rassberry PI (or any other python compatible computer)

### What we use
* python
* mqtt/paho/mosquitto
* sqlalchemy/sqlite
* bottle
* highcharts/highstock (graphs)
* handlebars (templates)
* twitter bootstrap

### Architecture
![Architecture diagram](https://rawgit.com/bkupidura/mgw/master/docs/img/MGW_MQTT.svg)