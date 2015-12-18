Sensors.config.json is used by moteino-gateway to perform actions for given metric.

Each sensor_type (ex. voltage, uptime, motion, ...) has own configuration.

Each configuration for given sensor_type (sensor_config), can have multiple actions defined.

### Priority
Priority for given sensor_type, lowest metrics will be handled first. Priority is defined for every action for given sensor_type. 

If priority is missing it will be set to 500.

### Action
List of actions (python functions) to execute when all conditions are true, it supports nested failback.

This is only field which is required for sensor_config.

Send email and push message to log:

    "action": [{"name": "send_mail"}, {"name": "log"}]

Send sms via local modem if it fails send email, also push message to log:

    "action": [{"name": "send_sms_at", "failback": [{"name": "send_mail"}]}, {"name": "log"}]

### Check_if_armed
Check if status['armed'] should be true, supports exceptions.

Armed should be 1 (armed):

    "check_if_armed": {"default": 1}

Armed should be 0 (disarmed):

    "check_if_armed": {"default": 0}

Armed should be 0 unless metric comes from board_id='10':

    "check_if_armed": {"default": 0, except: ["10"]}

If check_if_armed is missing, default value is:

    "check_if_armed": {
      "default": 0,
      "except": []
    }

### Action_interval
How offen (in seconds) perform action.

Default value is 0, perform action everytime.

### Threshold
Check if value reported by board should trigger action (we use python lambda here).

Reported metric is < 25:

    "threshold": "lambda x: int(x)<25"

Reported metric is == 0

    "threshold": "lambda x: int(x)==1"

Any value is valid:

    "threshold": "lambda x: True",

Default value is:

    "threshold": "lambda x: True"

### Fail_count
How many failures should occur before action.

Default value is 0, perform action on first sensor_data.

### Fail_interval
Time window for fail_count, older values will be removed.

Default value is 600 seconds.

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
This action_config will be merged with action config from global.config.json.

This allow to have different config for each sensor_config (ex. different sms recipient).

action_config inside global.config.json:

    "action_config": {
      "send_sms_at": {
        "recipient": ["+48000000000"],
        "port": "/dev/ttyUSB1",
        "speed": 19200,
        "enabled": 1
      }
    }

action_config inside sensors.config.json:

    "action_config": {
      "send_sms_at": {
        "recipient": ["+48111111111", "+48222222222"]
      }
    }

action_config used by moteino-gateway:

    "action_config": {
      "send_sms_at": {
        "recipient": ["+48111111111", "+48222222222"],
        "port": "/dev/ttyUSB1",
        "speed": 19200,
        "enabled": 1
      }
    }

Default value is {}, use action_config from global.config.json.

### Board_ids
List of boards on which this sensor_config is valid ([] means any board).

Sensor_config valid only for board with id '10'

    "switch": {
      "actions": [
        {
        "action": [{"name": "log"}],
        "message_template": "Switch pressed on board 10",
        "board_ids": ["10"]
        }
      ]
    }

Sensor_config valid only for board with id '10' and '11'

    "switch": {
      "actions": [
        {
        "action": [{"name": "log"}],
        "message_template": "Switch pressed on board 10 or 11",
        "board_ids": ["10", "11"]
        }
      ]
    }

Sensor_config valid only for any board'

    "switch": {
      "actions": [
        {
        "action": [{"name": "log"}],
        "message_template": "Switch pressed",
        }
      ]
    }

Default value is '[]' (valid on any board)

Every field for sensor_config except 'action' will be set to default if it missing.