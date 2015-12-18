Based on external geofence API it will handle 'armed' status.

Set armed to 1 when:

* Armed == 0
* All conf['geo_devices'] leaves geofence area

OR

* Geofence API not available

Set armed to 0 when

* Armed == 1
* At least 1 conf['geo_devices'] enters geofence area

Geofence API should return data in format: {"DEVICE_ID":{"action":"ACTION","time":TIME}, "DEVICE_ID2":{"action":"ACTION","time":TIME}}

    {"AAAAAAAA-BBBB-CCCC-DDDD-EEEEEEEEEEEE":{"action":"exited","time":1447746219}}

Updates to geofence API can be handled on iphone/android by:

IFTTT - https://ifttt.com
Geofancy - https://github.com/Geofancy

In example dir you can find geofencig API. Geofencing API should be running on public available server. Because of this please use SSL+strong password/long device id.

IFTTT recipe "If You enter or exit an area, then make a web request".
- if - "You enter or exit an area"
- then - "Make a web request"
- action url - http://example.com/geofence.php
- action method - POST
- action content-type - application/x-www-form-urlencoded
- action body - trigger={{EnteredOrExited}}&device=AAAAAAAA-BBBB-CCCC-DDDD-EEEEEEEEEEEE

IFTTT web req dosen't support basic-auth, so you should set $ignore_auth_for_devices to 1.

geofence.php curl examples:

Get status:

    $ curl example.com/geofence.php -u user:pass
    {"AAAAAAAA-BBBB-CCCC-DDDD-EEEEEEEEEEEE":{"action":"entered","time":1448045574}}

Update status:

    $ curl example.com/geofence.php --data 'device=AAAAAAAA-BBBB-CCCC-DDDD-EEEEEEEEEEEE&trigger=entered'

    $ curl example.com/geofence.php --data 'device=AAAAAAAA-BBBB-CCCC-DDDD-EEEEEEEEEEEE&trigger=exited'