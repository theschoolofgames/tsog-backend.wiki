####`GET /api/accounts`

### Parameters

| Param         | Type   | Description                 |
| ------------- |:------:| ---------------------------:|
| school_id     | String | ID of school which to query |

### Response format

Succeed

    {
      "succeed": true,
      "accounts": [
        {
          "user_id": "56236c7052b62b3924c03131",
          "name": "Clotilde",
          "password": 5,
          "avatar": {
            "sex": 0,
            "skin_id": 2,
            "hair_id": 1,
            "eye_id": 1,
            "mouth_id": 2,
            "nose_id": 4
          }
        },
        {
          "user_id": "56236c7052b62b3924c0314b",
          "name": "Phoebe",
          "password": 4,
          "avatar": {
            "sex": 1,
            "skin_id": 0,
            "hair_id": 0,
            "eye_id": 4,
            "mouth_id": 1,
            "nose_id": 4
          }
        },
        ...
      ]
    }

Failure

    {
      "succeed": false,
      "code": 401,
      "message": "Invalid school id."
    }

### Documentation

Retrieve information about all accounts of selected school