boards.yaml is list of boards in given environment. 

To sync (save in DB) boards descriptions use meact-manage:

    $ meact-manage --dir /etc/meact sync-db-desc

boards.yaml format:

      'BOARD_ID': "BOARD_DESC"
      'BOARD_ID2': "BOARD_DESC2"

Ex:

      '1': "Gateway"
      '11': "Room 1"
      '10': "Room 2"