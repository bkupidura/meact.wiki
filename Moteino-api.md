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

commands_mapping provide list of available commands for boards

    {
      '1': [
        {
          'name': 'measure', 
          'command': '%(board)s:1',
          'mqtt_topic': 'srl/write'
        }, 
        {
          'name': 'reboot',
          'command': '%(board)s:255',
          'mqtt_topic': 'srl/write'
        }
      ],
      'default': [
        {
          'name': 'reboot',
          'command': '%(board)s:255',
          'mqtt_topic': 'srl/write'
        }
      ]
    }

Key in commands_mapping is board_id, if there is no board_id (inside commands_mapping) for given board, default value will be used.

%(board)s is variable which will be replaced by board_id.

graphs_mapping provide list of available graphs and options for each graph.

    {
      'temperature': {
        chart_type: 'line',
        graph_title: 'Nodes temperature',
        y_axis_title: 'Temperature (C)',
        value_round: 1
      },
      'voltage': {
        chart_type: 'line',
        graph_title: 'Nodes voltage',
        y_axis_title: 'Voltage (V)',
        value_round: 2
      },
      'uptime': {
        chart_type: 'line',
        graph_title: 'Nodes uptime',
        y_axis_title: 'Uptime',
        value_round: 0
      },
      'failedreport': {
        chart_type: 'scatter',
        graph_title: 'Number of failed reports',
        y_axis_title: 'Failed reports',
        value_round: 0
      },
      'motion': {
        chart_type: 'scatter',
        graph_title: 'Detected motion',
        y_axis_title: 'Motion',
        value_round: 0
      },
      'rssi': {
        chart_type: 'line',
        graph_title: 'Nodes RSSI',
        y_axis_title: 'RSSI',
        value_round: 0
      }
    }

status_mapping provide mapping for 'status'. Now we have 2 types of data inside 'status'. One is service status (enabled/disabled). Second are custom values (ex. armed).

    {
      'Service': ['msd', 'mgw', 'srl', 'fence'],
      'Status': ['armed']
    }

disabled_elems list of html elements by ID which should be hidden. This allow to hide any part of dashboard (ex. hide status, map or graphs).