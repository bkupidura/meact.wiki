API delivers static dashboard and way to communicate over HTTP.

To override static files (ex. api/static/mappings.js, api/static/map.svg) copy those files into conf['user_static_dir']. API firstly look for static files in conf['user_static_dir'] if file is missing it will be served from conf['static_dir'].

API endpoints:

    GET /api/action/status - get current MQTT status
    POST /api/action/status - set status and publish it to MQTT
    POST /api/action/mqtt - send message over MQTT
    GET/POST /api/action/node - get latests metrics (from DB) for all boards
    GET/POST /api/action/node/<board_id> - get latests metrics (from DB) for given board
    GET/POST /api/action/graph/<sensor_type> - get metrics of given type (used by graphs)

Send data to MQTT via API:

    curl localhost:8080/api/action/mqtt -H "Content-Type: application/json" --data '{"data":{"asd": 10, "bsd": 20}, "topic":"xyz"}'

[Dashboard screens](https://github.com/bkupidura/mgw/tree/master/docs/img/dashboard)

### map.svg
File used to visualize location of boards on SVG image. This image can be plan of yours home.

To create SVG image you can use any [svg editor](http://svg-edit.googlecode.com/svn-history/r1771/trunk/editor/svg-editor.html)

Example svg can be found in api/static/map.svg.example

Dashboard maps boards to SVG elements by SVG 'id' tag. Tag should be in format 'board-BOARD_ID'.

### mappings.js
Allows to customize dashboard.

commands_mapping - provide list of available commands for boards

graphs_mapping - provide list of available graphs

status_mapping - provide mapping for 'status'

disabled_elems - list of html elements by ID which should be hidden