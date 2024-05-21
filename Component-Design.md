```mermaid
---
title: Animal example
---
classDiagram
    note "From Duck till Zebra"
    Lobby<|-- GameManager
    note for Duck "can fly\ncan swim\ncan dive\ncan help in debugging"
    GameManager: +mate()
    class GameManager{
        +InitCheck()
    }
    class Lobby{
        +OnShow()
        +OnShow()
    }
```

Function | Description | Parent
-- | -- | --
GameManager.InitCheck | Game event message send event "GoToLobby" or "GoToTutorial" | Slash Progress100
Lobby.OnShow | Lobby will show all buttons and add listeners into them. | GameManager.InitCheck
Lobby.PlayPuzzle | When the user clicks into the "PlayPuzzle" button. | Lobby.OnShow
Access into game play
GameModes.NewGame | ClearData and StartGame | Lobby.PlayPuzzle
GameModes.StartGame | SetModeAndChallenge and GetReadyPopup.ShowPopup | GameModes.NewGame
GameModes.SetModeAndChallenge | modeClassiccurrentMode.gameObject.SetActive(true); | GameModes.StartGame
GameModeClassic.SetUpMode | game gird reset stateset up quest level | GameModes.SetModeAndChallenge
  |   |  
GameModes.onStartGame?.Invoke() | The event trigger start game mode | GameModes.StartGame
GameModeClassic.OnStartGame | The listener listen start game event | onStartGame?.Invoke()
Wait drag event
GameGrid |   |  
GameChecking |   |  
GameUserSlot |   |  

