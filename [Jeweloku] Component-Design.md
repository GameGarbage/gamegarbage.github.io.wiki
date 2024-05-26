```
https://mermaid.js.org/syntax/classDiagram.html#class-labels
https://docs.unity3d.com/ScriptReference/MonoBehaviour.html
```
```mermaid
---
title: Game Component
---
classDiagram
    GameManager--|> Lobby
    Lobby--|> GameModes
    GameModes--|> GameModeClassic
    class GameManager{
        +InitCheck()
    }
    class Lobby{
        +OnShow()
        +PlayPuzzle()
    }
    class GameModes{
        +NewGame()
        +StartGame()
        +SetModeAndChallenge()
    }
    class GameModeClassic{
        +OnStartGame()
    }
```


GameGird
-- |
cellsData is array(8,8) to handle grid table
tiles is object contain tile (object user play)
How to get an index tile? GetIndex(tile, "Column")
SetUpCellsData: Setup on awake

IAPManager 
-- |
IAPManager is manager in app purchase.

GameManager
-- |
Game manager is an object, it manages assets, sound, ads, leaderboard, game items ...
Start: wait IAPManager init

GameModeClass
-- |
Game Mode is a specific "game play", it contains grid table, game user slot, game checking.

GameChecking
-- |
run each Update event
SetShadow, SetVirtual

GameModes
-- |
Game Mode manager to expose interface for outside call, it contains refs to specific game play as game grid ref, game user slot ref, game score ref, game checking ref.

GameScore
-- |
Object manage score
AddScore > gameModes.modeClassic.starBar.CheckScore

| Function                        | Description                                                 | Parent                        |
| ------------------------------- | ----------------------------------------------------------- | ----------------------------- |
| GameManager.InitCheck           | Game event message send event "GoToLobby" or "GoToTutorial" | Slash Progress100             |
| Lobby.OnShow                    | Lobby will show all buttons and add listeners into them.    | GameManager.InitCheck         |
| Lobby.PlayPuzzle                | When the user clicks into the "PlayPuzzle" button.          | Lobby.OnShow                  |
|                                 | Access into game play                                       |                               |
| GameModes.NewGame               | ClearData and StartGame                                     | Lobby.PlayPuzzle              |
| GameModes.StartGame             | SetModeAndChallenge and GetReadyPopup.ShowPopup             | GameModes.NewGame             |
| GameModes.SetModeAndChallenge   | modeClassiccurrentMode.gameObject.SetActive(true);          | GameModes.StartGame           |
| GameModeClassic.SetUpMode       | game gird reset stateset up quest level                     | GameModes.SetModeAndChallenge |
|                                 |
| GameModes.onStartGame?.Invoke() | The event trigger start game mode                           | GameModes.StartGame           |
| GameModeClassic.OnStartGame     | The listener listen start game event                        | onStartGame?.Invoke()         |


