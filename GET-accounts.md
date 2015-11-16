####`GET /api/games`

### Parameters

| Param         | Type   | Description                  |
| ------------- |:------:| ----------------------------:|
| user_id       | String | ID of student which to query |

### Response format

Succeed

    {
      "succeed": true,
      "games": [
        {
          "game_id": "56236595abd71555234a5c9c",
          "game_name": "TSOG - Alphabet",
          "icon": "http://104.197.109.251/games/icon/56236595abd71555234a5c9c.png",
          "android_bundle": "com.hub102.tsog.alphabet",
          "ios_bundle": "com.hub102.tsog.alphabet",
          "config": "game custom config"
        },
        ...
      ]
    }

Failure

    {
      "succeed": false,
      "code": 401,
      "message": "Invalid Student"
    }

### Documentation

Retrieve information about all games of selected user