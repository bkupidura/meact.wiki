Sensors.config.json is used by moteino-gateway to perform actions for given metric.

* 'action' - list of actions (python functions) to execute in case of failure, it supports nested failback
* 'check_if_armed' - check if status['armed'] should be true, supports exceptions
* 'action_interval' - how offen perform action
* 'threshold' - check if value reported by board should trigger action (we use python lambda here)
* 'fail_count' - how many failures should occur before action
* 'fail_interval' - time window for fail_count, older values will be removed
* 'message_template' - format message for notify actions
* 'priority' - priority for given metric, lowest metrics will be handled first
* 'action_config' - this action_config will be merged with action config from global.config.json, this allow to have different config for each sensor_type (ex. different sms recipient)
* 'board_ids' - list of boards on which this sensor_config is valid ([] means any board)

Every field for sensor_config except 'action' will be set to default if it missing.