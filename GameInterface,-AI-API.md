# GameInterface API
* LoadAi(ai: AI, id: int) : StatusCode
* NextStep(turn: PlayerTurn): GameTurn
* GetStatus() : StatusCode
* GameInit(gameSettings : Json) : StatusCode
* GetHelp() : Json // Как настраивать игру

## PlayerTurn
* StatusCode : StatusCode
* TurnData: Json

## GameTurn
* StatusCode : StatusCode
* NextPlayerID : int
* PlayerData : Json

## StatusCode 
* IS_OVER
* SUCCESS
* ...
* _**TODO**_: подумать над использованием стандартных кодов ответа

# AI
* NextStep(PlayerData : Json) : Json
* GetStatus() : StatusCode
