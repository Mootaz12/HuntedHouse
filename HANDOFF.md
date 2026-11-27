# Handoff — Unity Learn "3D Stealth Game: Haunted House" via MCP

## Goal
Build the Unity Learn course in this project, tutorial by tutorial, using the Unity MCP tools.
Explain each step briefly (the user is learning). After each tutorial, stop so the user can test it.
Commit only after the user says "commit and next".
Course: https://learn.unity.com/course/3d-stealth-game-haunted-house/unity-version?version=6.3
Tutorial URL: `https://learn.unity.com/course/3d-stealth-game-haunted-house/tutorial/<slug>?version=6.3`.
Fetch each tutorial page before implementing it, using the web-fetch agent.

## Outline (10 tutorials)
| # | Slug | Title |
|---|---|---|
| 1 | scene-setup-1 | Scene setup |
| 2 | set-up-player-movement | Set up Player movement |
| 3 | animate-your-player-character | Animate your Player character |
| 4 | set-up-your-camera | Set up your camera |
| 5 | create-static-enemies | Create static enemies |
| 6 | create-dynamic-enemies | Create dynamic enemies |
| 7 | ending-the-game-1 | Ending the game |
| 8 | add-audio-to-your-game-1 | Add audio to your game |
| 9 | bonus-features-1 | Bonus features |
| 10 | publish-and-share-your-game | Publish and share your game |

## Environment
- Unity 6.6 (`6000.6.10f1`) on Linux. The course targets 6.0–6.3; any Unity 6 version works.
- Project: `/home/mo3taz/learning/game_dev/HauntedHouse`, made from the Universal 3D template.
- Load the `unity-mcp-skill` skill before using the MCP tools.
- Lessons from AdventureGame (`../AdventureGame`):
  - Stop Play mode before editing the scene.
  - Verify animation keyframes after saving a clip.
  - Use UnityEngine.Object in execute_code.
  - Delete assets with manage_asset.
  - Call AssetDatabase.SaveAssets after changing settings.

## Git
- Commit as user `Mootaz12`, email `mootazbellehweslati@gmail.com`.
- Commit messages are one line, with no prefix and no AI attribution.
- Remote: TBD. The user will create the GitHub repo. Push over the SSH alias `git@github-Mootaz12:Mootaz12/<repo>.git`.

## Setup by the user (check before building)
1. Unity Hub > New project > **Universal 3D**. Name it `HauntedHouse` and put it in `~/learning/game_dev`.
2. Package Manager > + > Install package from git URL:
   `https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#main`.
   Then go to Window > MCP for Unity, set Transport to **Stdio**, select the client **Claude Code**, and click Configure.
3. Import the Asset Store package "3D Stealth Game: Haunted House" via Package Manager > My Assets:
   https://assetstore.unity.com/packages/essentials/tutorial-projects/3d-stealth-game-haunted-house-143848
   - Accept the project-settings overwrite.
   - The assets land in `Assets/_3DStealthGame`.
   - Delete the other default folders under Assets.
4. Move this file into the project as `HANDOFF.md`.
5. Start Claude in that folder and say "read HANDOFF.md and start the course".
