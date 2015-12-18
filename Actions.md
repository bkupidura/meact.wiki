Every action is simple python function which will do 'smth'. Moteino-ateway execute actions with multiprocessing.Process().

List of actions can be found inside moteino-sensors/action/ directory.

Every action should have defined TIMEOUT and return proper exit code (0 sucess, >0 error). Exitcode 255 is used by gateway for action which didn't finish before TIMEOUT.
