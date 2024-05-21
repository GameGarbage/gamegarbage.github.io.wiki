<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-cddece51-7fff-14e8-2cc4-cf9b446b0ddb"><div dir="ltr" style="margin-left:-47.25pt;" align="left">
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

</div><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:579px;"><img src="https://lh7-us.googleusercontent.com/D0N0WK50SS6Yg2w1gFYnYlFhQ-TIdxp7gbEnVQ79Fz6QBZCk1onHq6KXAl5cUd_igOgM1e7G34J7koOWPriitHjEZD6ezDAyeoc7BHLT9VqXJEhFN0yKh1ICD6nZqcXrJg9mhPOMohjNxWeq9jXEw74" width="624" height="579" style="margin-left:0px;margin-top:0px;" /></span></span></p></b><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>