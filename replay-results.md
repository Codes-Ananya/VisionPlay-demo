# Synthetic replay evidence

The replay came from the project's deterministic console fixture. It injects timestamped synthetic landmark observations at 20 updates per second for 16.55 seconds. The capture was rendered on Windows using Pygame, with an in-memory score database.

| Check | Observed outcome |
|---|---|
| Guest entry and Balloon Pop | Library → lobby → game → pause → game → results → library |
| Two-player Reaction Targets | Library → lobby → game → results → library |
| Result storage | Guest's expected score of 10 appeared on each game leaderboard |
| Automated suite | 23 tests passed on Windows |

The intentional pause in this replay is a scripted gesture. The recording does not demonstrate a person leaving the camera frame. Live webcam calibration, camera-to-tracker behavior, and play on a TV are separate hardware checks.
