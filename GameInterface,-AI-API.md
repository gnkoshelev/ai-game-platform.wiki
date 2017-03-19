# GameInterface API
* LoadAi(ai: AI, id: int) : StatusCode
* NextStep(turn: PlayerTurn): GameTurn
* GetStatus() : StatusCode

## PlayerTurn
* StatusCode : StatusCode
* TurnData: Json

## GameTurn
* StatusCode : StatusCode
* NextPlayerID : int
* PlayerData : Json

## StatusCode _**TODO**_: подумать над использованием стандартных кодов ответа
* IS_OVER
* SUCCESS
* ...

# AI
* NextStep(PlayerData : Json) : Json
* GetStatus() : StatusCode
