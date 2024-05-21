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


