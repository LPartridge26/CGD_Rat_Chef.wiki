## BP_BaseCharacter
Handles common interactions with Minigame actors (can start? StartGame), it also switches player input accordingly. Forwards Tap/Hold input to 
`BP_MinigameBase`.
### Derived
- `BP_ThirdPersonCharacter` (Chef)
- `BP_RatCharacter` (Rat lol)

## BP_MinigameBase
Lives in the world to be interacted with from a player, when StartGame is called, spawns the configured minigame UI (`UI_MinigameBase`) and the correct progress bar (Depending if Rat or Chef interacted). Updates progress bar when score is added via interface (`BPI_ProgressBar`). Receives Tap/Hold input from `BP_BaseCharacter` and forwards it to `UI_MinigameBase`
### Derived
- `BP_MiniGame_Frying`
- `BP_MiniGame_Fishing`
- `BP_MixingMinigame`
- `BP_Minigame_Pipes`
- `BP_MiniGame_Wires`
- `BP_MiniGame_Poop`

## UI_MinigameBase
Holds reference to the `BP_MinigameBase` that spawned it to call AddScore and receive Tap/Hold input
### Derived
- `UI_FryingMiniGame`
- `UI_FishingMiniGame`
- `UI_MixingGui`
- `UI_Minigame_Pipes`
- `UI_MiniGame_Wires`
- `UI_MiniGame_Poop`
