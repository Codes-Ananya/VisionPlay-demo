# VisionPlay

VisionPlay is an offline motion arcade built for a Windows PC, a TV, and a webcam. Its five games share a tracking pipeline for hands and body movement. The same console handles gesture navigation, game transitions, and local scores.

**[Watch the 17-second synthetic replay](https://github.com/Codes-Ananya/VisionPlay-demo/releases/download/replay-v1/synthetic-replay.mp4)** · **[See what the replay verified](replay-results.md)**

![VisionPlay game library rendered at the end of the synthetic replay](media/replay.png)

## How it works

```mermaid
flowchart LR
    A["Webcam frames"] --> B["OpenCV capture and MediaPipe landmarks"]
    B --> C["Associate hands with pose wrists"]
    R["Scripted landmark observations"] --> D["Smooth landmarks and track player IDs"]
    C --> D
    D --> E["Console state machine"]
    E --> F["Menu gestures"]
    E --> G["Game actions"]
    G --> H["Local SQLite scores"]
```

**Calibration.** The player holds a pointing hand at the center, upper-left, and lower-right of their comfortable reach. The console previews the fingertip and proposed rectangle before the player saves it. This maps a person's reach to the controls. The manual setup covers the same task with explicit corner capture.

**Tracking loss.** Hand positions are smoothed and player IDs follow torso position. When an active player disappears, gameplay freezes. After more than four seconds of sustained loss, the console opens the pause screen and prompts the player to restart. Long occlusions and players crossing paths can disrupt ID assignment.

**Testing.** The scripted replay supplies landmark observations at the tracker boundary and checks scene transitions and leaderboard entries. I also ran the 23 automated tests on Windows. The replay exercises game and menu behavior downstream of camera inference. Live calibration, camera tracking, and TV play still need a recorded hardware walkthrough.
