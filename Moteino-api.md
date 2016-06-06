API delivers static dashboard and way to communicate over HTTP.

To override static files (ex. api/static/map.svg) copy those files into conf['user_static_dir']. API firstly look for static files in conf['user_static_dir'] if file is missing it will be served from conf['static_dir'].

API endpoints:

    GET /api/status - get current MQTT status
    POST /api//status - set status and publish it to MQTT
    POST /api/mqtt - send message over MQTT
    GET/POST /api/board - get latests metrics (from DB) for all boards
    GET/POST /api/board/<board_id> - get latests metrics (from DB) for given board
    GET/POST /api/graph/<sensor_type> - get metrics of given type (used by graphs)

Send data to MQTT via API:

    curl localhost:8080/api/mqtt -H "Content-Type: application/json" --data '{"data":{"asd": 10, "bsd": 20}, "topic":"xyz"}'

[Dashboard screens](https://github.com/bkupidura/mgw/tree/master/docs/img/dashboard)

### map.svg
File used to visualize location of boards on SVG image. This image can be plan of yours home.

To create SVG image you can use any [svg editor](http://svg-edit.googlecode.com/svn-history/r1771/trunk/editor/svg-editor.html)

Example svg can be found in api/static/map.svg.example

Dashboard maps boards to SVG elements by SVG 'id' tag. Tag should be in format 'board-BOARD_ID'.

### app.js
Allows to customize dashboard.

commands provide list of available commands for boards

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

Key in commands_mapping is board_id, if there is no board_id (inside commands) for given board, default value will be used.

%(board)s is variable which will be replaced by board_id.

graphs provide list of available graphs and options for each graph.

    {
      'temperature': {
        type: 'line',
        tittle: 'Nodes temperature',
        yAxisLabel: 'Temperature (C)',
        yRound: 1
      },
      'voltage': {
        type: 'line',
        tittle: 'Nodes voltage',
        yAxisLabel: 'Voltage (V)',
        yRound: 2
      },
      'uptime': {
        type: 'line',
        tittle: 'Nodes uptime',
        yAxisLabel: 'Uptime',
        yRound: 0
      },
      'failedreport': {
        type: 'scatter',
        tittle: 'Number of failed reports',
        yAxisLabel: 'Failed reports',
        yRound: 0
      },
      'motion': {
        type: 'scatter',
        tittle: 'Detected motion',
        yAxisLabel: 'Motion',
        yRound: 0
      },
      'rssi': {
        type: 'line',
        tittle: 'Nodes RSSI',
        yAxisLabel: 'RSSI',
        yRound: 0
      }
    }

status provide mapping for 'status'. Now we have 2 types of data inside 'status'. One is service status (enabled/disabled). Second are custom values (ex. armed).

    {
      'Service': ['msd', 'mgw', 'srl', 'fence'],
      'Status': ['armed']
    }

offline_timeout is used to mark board as offline.