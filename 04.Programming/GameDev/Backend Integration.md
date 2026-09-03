### What you need to give the AI, every time

**1. This finished `RansomwareGameManager.cs`** — as the reference pattern to copy (API calls, marker completion, popup integration, input restore fix).

**2. The specific mission's own current manager script** — e.g. `PhishingGameManager.cs`, whatever it's called — so the AI merges the pattern into that mission's actual quiz/game logic instead of guessing its structure.

**3. `APIModels.cs`, `APIConfig.cs`, and `APIService.cs`** — yes, these too, at least the first time. Here's why it's not optional:

- The AI needs `missionCode` values to match your backend's `code` field per mission (`"phishing"`, `"deepfake_ceo"`, `"trojan_detection"`, etc.) — these are visible in your backend JSON response, not in `RansomwareGameManager.cs` itself.
- `APIService.UpdateMissionCompletion()` and `GetPlayerState()` are already generic — they take `missionCode` as a parameter. **You won't need to touch `APIService.cs` at all for new missions** — every mission manager just calls the same two existing methods with a different `missionCode` string. So including it is mostly for context/verification, not because it needs edits.
- If you skip giving `APIModels.cs`, the AI might invent field names for `Mission`/`PlayerState` instead of reusing your actual ones, causing silent JSON parse mismatches.

**4. `MissionReplayConfirmationUI.cs`** — so the AI knows `MissionReplayConfirmationUI.Instance.Show(...)` already exists and reuses it, rather than generating a second popup system per mission (which would defeat the whole point of centralizing it).

**5. `CursorFocusHandler.cs`** — small but relevant, since `RansomwareGameManager` references `CursorFocusHandler.missionUIActive` directly; the AI should know that's a static flag it just sets, not something to reimplement.

### Practical prompt structure per mission

Something like:

> "Here's my finished reference implementation (`RansomwareGameManager.cs`) that handles mission completion saving, replay confirmation popup, and player input fixes. Here's `[PhishingGameManager.cs / whatever]`'s current code. Here's `APIModels.cs`/`APIConfig.cs`/`APIService.cs` for context (don't need changes, just for accuracy) and `MissionReplayConfirmationUI.cs`/`CursorFocusHandler.cs` for reference. Apply the same pattern to this mission — its `missionCode` should be `"phishing"`."