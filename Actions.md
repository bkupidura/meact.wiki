Every action is simple python function which will do 'smth'. Moteino-gateway execute actions with multiprocessing.Process().

List of actions can be found inside moteino-sensors/action/ directory.

Every action should have defined TIMEOUT and return proper exit code (0 sucess, >0 error). Exitcode 255 is used by gateway for action which didn't finish before TIMEOUT.

Default timeout for action is 10 seconds.

Every action should take 2 arguments. 

First is used to pass sensor_data.

    {
      'board_id': '123',
      'sensor_type': 'voltage',
      'sensor_data': '3.2',
      'message': 'voltage on board living room (123) reports value 3.2'
    }

Second is used to pass action_config. Action config can be differ for each action. Action config send to action is result of merge action_config[sensor_type'] from global.config.json and sensors.config.json.

    {
      'endpoint': 'https://maker.ifttt.com/trigger',
      'auth_key': 'authkey',
      'enabled': 1
    }
