####`POST /api/gameProgress`

### Parameters

| Param         | Type   | Description                                 |
| ------------- |:------:| --------------------------------------------|
| user_id       | String | ID of student which to identify             |
| game_id       | String | ID of played game which to identify         |
| data          | String | Game defined data that need server to store |
### Response format

Succeed

    {
      "succeed": true
    }

Failure

    {
      "succeed": false,
      "code": 401,
      "message": "Invalid Student"
    }

    {
      "succeed": false,
      "code": 401,
      "message": "Invalid Game"
    }

### Documentation

Retrieve information about all games of selected user