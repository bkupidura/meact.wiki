    $ apt-get install dh-autoreconf mosquitto mosquitto-clients
    $ git clone https://github.com/bkupidura/meact.git
    $ cd meact
    $ pip install .

Copy and modify configuration files:

    $ cp meact/examples/global.yaml global.yaml
    $ cp meact/examples/boards.yaml boards.yaml
    $ cp meact/examples/sensors.yaml sensors.yaml

Create DB (if not created before):

    $ meact-manage --dir /dir/with/config create-db
    $ meact-manage --dir /dir/with/config sync-db-desc

Start meact services (use supervisor/systemd if needed):

    $ meact-api --dir /dir/with/config
    $ meact-srl --dir /dir/with/config
    $ meact-dbsm --dir /dir/with/config
    $ meact-executor --dir /dir/with/config
    $ meact-feeder --dir /dir/with/config

### Supervisor
    [program:meact-executor]
    command=/usr/local/bin/meact-executor --dir /root/meact/
    ...

### Systemd
    [Install]
    WantedBy=multi-user.target

    [Unit]
    Description=meact-executor
    After=network.target

    [Service]
    ExecStart=/usr/local/bin/meact-executor --dir /root/meact/
    Restart=on-failure

    [Install]
    WantedBy=default.target

### Running tests
Meact has a bunch of tests that helps in development. Tests are run by pytest with tox as automation tool.

First, install tox:

    $ pip install tox

Then run tox (it will prepare virtual environment and install all requirements):

    $ tox