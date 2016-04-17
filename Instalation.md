    $ git clone https://github.com/bkupidura/mgw.git
    $ cd mgw
    $ pip install .
    $ apt-get install mosquitto mosquitto-clients

Copy and modify configuration files:

    $ cp global.config.json.example global.config.json
    $ cp boards.config.json.example boards.config.json
    $ cp sensors.config.json.example sensors.config.json

Run gateway and create DB (if not created before):

    $ moteino-dbsm --dir /dir/with/dbsm/config --create-db
    $ moteino-dbsm --dir /dir/with/dbsm/config --sync-db-desc
    $ moteino-gateway --dir /dir/with/gateway/config

Start other MGW services (use supervisor if needed):

    $ moteino-api --dir /dir/with/mgw/api/config
    $ moteino-fence --dir /dir/with/mgw/fence/config
    $ moteino-srl --dir /dir/with/mgw/srl/config
    $ moteino-dbaq-msd --dir /dir/with/mgw/dbaq/config
    $ moteino-dbsm --dir /dir/with/mgw/dbsm/config

### Supervisor
    [program:moteino-gateway]
    command=/usr/local/bin/moteino-gateway --dir /root/mgw/main
    [program:moteino-api]
    command=/usr/local/bin/moteino-api --dir /root/mgw/main/api
    [program:moteino-fence]
    command=/usr/local/bin/moteino-fence --dir /root/mgw/main/fence
    [program:moteino-srl]
    command=/usr/local/bin/moteino-srl --dir /root/mgw/main/srl
    [program:moteino-dbaq-msd]
    command=/usr/local/bin/moteino-dbaq-msd --dir /root/mgw/main/dbaq
    [program:moteino-dbsm]
    command=/usr/local/bin/moteino-dbsm --dir /root/mgw/main/dbsm

### Running tests
MGW has a bunch of tests that helps in development. Tests are run by pytest with tox as automation tool.

First, install tox:

    $ pip install tox

Then run tox (it will prepare virtual environment and install all requirements):

    $ tox