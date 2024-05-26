```mermaid
sequenceDiagram
    GameManager->>Lobby: InitCheck()
    Lobby-->>Lobby: OnShow()
    Lobby-->>GameModes: PlayPuzzle()
    GameModes-)GameModes: NewGame()
    GameModes-)GameModes: StartGame()
    GameModes-)GameModeClassic: SetModeAndChallenge()
```