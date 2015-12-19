Boards.config.json is list of boards in given environment.

Only synced boards will be showed by API dashboard. 

To sync (save in DB) boards descriptions use moteino-gateway:

    $ moteino-gateway --sync-db-desc

Boards.config.json format:

    {
      "BOARD_ID": "BOARD_DESC",
      "BOARD_ID2": "BOARD_DESC2"
    }

    {
      "1": "Gateway",
      "11": "Room 1",
      "10": "Room 2"
    }