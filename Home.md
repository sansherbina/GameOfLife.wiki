Rest for create new game 
URL http://localhost:8080/gameOfLife/game/ 
METHOD PUT
{
    "boardSize":3,
    "liveCells":[{"x":0, "y":0}, {"x":0, "y":1}, {"x":1, "y":0}]
}

Output
{
  "startGameResponseDto": {
    "gameId": 1
  }
}

Rest for make steps in game
URL http://localhost:8080/gameOfLife/game/{gameId}
METHOD POST
{
    "stepsCount":3
}

Output
{
  "gameStateDto": {
    "boardSize": 3,
    "status": "FINISHED",
    "id": 1,
    "boardStates": [
      [
        {
          "x": 0,
          "y": 0
        },
        {
          "x": 1,
          "y": 0
        },
        {
          "x": 0,
          "y": 1
        }
      ],
      [
        {
          "x": 0,
          "y": 0
        },
        {
          "x": 1,
          "y": 0
        },
        {
          "x": 0,
          "y": 1
        },
        {
          "x": 1,
          "y": 1
        }
      ]
    ]
  }
}

Rest for get game by id
http://localhost:8080/gameOfLife/game/{gameId}
METHOD GET

Output
{
  "gameStateDto": {
    "boardSize": 3,
    "status": "FINISHED",
    "id": 1,
    "boardStates": [
      [
        {
          "x": 0,
          "y": 0
        },
        {
          "x": 1,
          "y": 0
        },
        {
          "x": 0,
          "y": 1
        }
      ],
      [
        {
          "x": 0,
          "y": 0
        },
        {
          "x": 1,
          "y": 0
        },
        {
          "x": 0,
          "y": 1
        },
        {
          "x": 1,
          "y": 1
        }
      ]
    ]
  }
}