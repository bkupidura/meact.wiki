sensors.yaml is used by meact-executor to perform actions for given metric.

Each sensor_type (ex. voltage, uptime, motion, ...) has own configuration.

Each configuration for given sensor_type (sensor_config), can have multiple actions defined.

Simplest sensor_config could be:

    voltage:
      actions:
        - action:
            - name: 'log'

This will be extended with default values to:

    voltage:
      priority: 500
      actions:
        - action:
            - name: log
          action_interval: 0
          check_status: []
          check_metric: []
          threshold:
            lambda: 'lambda: True'
          message_template: '{sensor_type} on board {board_desc} ({board_id}) reports value {sensor_data}'
          action_config: {}
          board_ids: []


### Priority
Priority for given sensor_type, lowest metrics will be handled first. Priority is defined for sensor_type. 

Default value is 500.

### Action
List of actions (python functions) to execute when all conditions are true, it supports nested failback.

This is only field which is required for sensor_config.

Send email and push message to log:

    action:
      - name: "send_mail"
      - name: "log"

Send sms via local modem if it fails send email, also push message to log:

    action:
      - name: "send_sms_at"
        failback: 
          - name": "send_mail
      - name: "log"

### Check_status
Check if status for given name have given value.

* name - name of status
* threshold
  * lambda - threshold lambda function
  * transform - transformation lambda function

Armed should be 1 (armed):

    check_status:
      - name: "armed"
        threshold:
          lambda: "lambda x: int(x)==1"

Armed should be 0 (disarmed):

    check_status:
      - name: "armed"
        threshold:
          lambda: "lambda x: int(x)==0"

Default value is [].

### Check_metric
It can be used to check historical metrics.

* sensor_type - type of sensors we want to check
* board_ids - for which boards we want to get historical data. Special board_id '{board_id}' can be used to get 
  metrics for the same board as sensor_data['board_id']
* threshold
  * lambda - threshold lambda function
  * transform - transformation lambda function
* start_offset - how old values we should get, values should be newer than now()+start_offset
* end_offset - how old values we should get, values should be older than now()+end_offset
* value_count
  * count - how many values we want to get
  * type - from which table (Metric/Last_Metric) we want to get values

Get 2 records for 'ping_gw' sensor_type from Metric table:

    check_metric:
      - sensor_type: 'ping_gw'
        board_ids:
          - '{board_id}'
        threshold:
          lambda: "lambda x: len(x) == 2"
        start_offset: -3600
        end_offset: -10
        value_count:
          type: "Metric"
          count: 2


Default value is [].

### Action_interval
How offen (in seconds) perform action.

Default value is 0, perform action everytime.

### Threshold
Check if value reported by board should trigger action (we use python lambda here).

* threshold
  * lambda - threshold lambda function
  * transform - transformation lambda function

Reported metric is < 25:

    threshold:
      lambda: "lambda x: int(x)<25"

Reported metric is == 0

    threshold:
      lambda: "lambda x: int(x)==0"

Any value is valid:

    threshold:
      lambda: "lambda: True"

If lambda function expect 0 arguments (lambda: ...), no argument will be passed. This can be useful for 'always true' or 'always false' functions.

If lambda function expect 1 argument (lambda x: ...), argument passed to function will be current sensor_data.

Each threshold can also define 'transform'. Transform is also lambda function, which will be executed before 'lambda'. This can be used to perform 'pre-check' data modification:

Transform data to get difference between current time and given value, after that check if data is older than 300s:

    threshold:
      lambda: 'lambda x: int(x)>300'
      transform: 'lambda x: int(time.time()) - int(x)'

Default value is:

    threshold:
      lambda: "lambda: True"

### Message_template
Format message for notify actions.

You can use variable names available inside sensor_data to format message.

Currently available variables:
* board_id
* board_desc
* sensor_type
* sensor_data

Default value is:

    "message_template": "{sensor_type} on board {board_desc} ({board_id}) reports value {sensor_data}"

### Action_config
This action_config will be merged with action config from global.yaml.

This allow to have different config for each sensor_config (ex. different sms recipient).

action_config inside global.yaml:

    action_config:
      send_sms_at:
        recipient:
          - "+48000000000"
        port: "/dev/ttyUSB1"
        speed: 19200
        enabled": 1


action_config inside sensors.yaml:

    action_config:
      send_sms_at:
        recipient:
          - "+48111111111"
          - "+48222222222"

action_config used by meact-executor:

    action_config:
      send_sms_at:
        recipient:
          - "+48111111111"
          - "+48222222222"
        port: "/dev/ttyUSB1"
        speed: 19200
        enabled: 1


Default value is '{}', use action_config from global.yaml.

### Board_ids
List of boards on which this sensor_config is valid ([] means any board).

Sensor_config valid only for board with id '10':

    switch:
      actions:
        - action: 
            - name": "log"
          message_template: "Switch pressed on board 10"
          board_ids: ["10"]


Sensor_config valid only for board with id '10' and '11':

    switch:
      actions:
        - action:
            - name: "log"
          message_template: "Switch pressed on board 10 or 11",
          board_ids: ["10", "11"]

Sensor_config valid only for any board:

    switch:
      actions:
        - action:
            - name: "log"
          message_template: "Switch pressed"

Default value is '[]' (valid on any board)

Every field for sensor_config except 'action' will be set to default if it missing.