# APNA XI player guide

[Download for Android](https://github.com/afzalrehman/APNA-XI/releases/latest/download/APNA-XI.apk) · [Roman Urdu](URDU.md) · [Gameplay](https://github.com/afzalrehman/APNA-XI/releases/latest/download/APNA-XI-Gameplay.mp4)

![Mode selection](docs/home.jpg)

## Choose a mode

| Mode | How to play |
| --- | --- |
| Offline practice | Play against CPU opponents on one phone. Voice and online Club features are unavailable. |
| Online teams | Each participant uses their own phone. Keep both captains in the app. An internet connection is required. |
| LAN / Private VPN | For groups that already have a compatible game host. Enter the host address supplied by your organiser. The hosted Club API is not a LAN game host. |

## Teams and room codes

For two organised teams, each captain chooses **3v3** or **5v5** and creates a named team. Use the same size. Choose a shirt number that is free in your squad. Share your own code with teammates. They use **Join team**. The captain sets positions in the team lobby.

One captain enters the other team's code under **Challenge**. The receiving captain accepts or declines. Once paired, late teammates can still use their team's code while the lobby is open. Start when ready or use the available CPU fill option for empty positions.

For a single room, host a quick match and give friends the room code. When joining a room, choose **Player**, **Watch** or **Referee**. A referee joins before kickoff, pauses play and can award a kick to either side or resume. Watching and refereeing use match rooms, not a team waiting for a challenge.

## On the court

![Charging a shot](docs/futsal.jpg)

| Control | Action |
| --- | --- |
| Left joystick | Drag to run and steer. |
| Sprint | Hold for a burst of pace. Watch the stamina bar. |
| Pass | Face a teammate and tap to release the ball. |
| Shoot | Hold to charge, then release. A quick tap gives a softer shot. |
| Tackle | Try to win the ball. A mistimed challenge can concede a foul. |
| Camera | Switch between close, pitch and wide views. |
| Celebration | When your player scores, tap a move before play restarts. |

### Skill moves in 3v3 and 5v5

Keep the ball close and use **Skill** next to Tackle. Cuts follow the direction your footballer faces.

| Gesture | Move | Keyboard |
| --- | --- | --- |
| Tap | Stepover | F |
| Swipe left | Left cut | Q |
| Swipe right | Right cut | E |
| Swipe up | Roulette spin | R |
| Swipe down | Pullback | X |

Try a pullback as the defender approaches. When the Skill label returns, cut into space and release Shoot. Each move costs stamina. A defender can still intercept the ball. Update both teams to 1.5.0 before playing.

### Penalties and free kicks

Challenge one opponent or practise against the CPU. Hold on the goal and release on your target. As keeper, touch the spot you want to cover and drag to adjust. Free kicks add curve. Five attempts each are followed by sudden death if the scores are level.

### Stadium crowd

Tap the people icon near the camera control during a match. In a duel it sits beside the exit button. Drag the slider to adjust the crowd from 0 to 100 percent. The game remembers this setting. At zero the crowd is silent and voice chat stays available. Joining voice automatically lowers stadium volume. The match clock keeps running while the panel is open.

### Voice

Tap **Join voice** and grant microphone access only if you want to speak. **Mic** toggles outgoing audio. **Speaker** controls what you hear. **Team only** restricts voice to teammates. **All voice** allows communication with opponents who have also opted in. Leave the call to stop microphone capture.

### Club and equipment

Open **Kit studio** to set a name, crest, colours, boots and number. Tap a gallery card to compare venues or ball behaviour. City Park, Indoor Arena and Valley Field accept both formats. Sunset Court takes 3v3. Skyline Five and Coast Stadium take 5v5. Royal Dome supports both.

An invitation is required for first-time Club registration. Guest players can skip it. Signed-in members start with 100 coins. A saved win adds 20 coins, a draw or loss adds 10. Coast Stadium costs 80, Royal Dome 120 and the Midnight Gold kit 40. The weekly table uses UTC weeks and awards three points for a win and one for a draw. Results are reported by participating clients and intended for friendly play.

## Connection help

1. Update all phones to the same release. Check the eight digits and confirm that the room is still open.
2. Try **Network → Auto**. If you previously entered custom relay settings, reset and save them first.
3. Keep the captain's app in the foreground. Try a shared Wi-Fi network without client isolation.
4. If Wi-Fi works and mobile data fails, the carrier may block direct connections. Use **Network → Test**. Relay-only mode requires a reachable TURN service. Relay availability is not guaranteed.
5. If only voice fails, check the microphone permission, speaker, volume and team channel on both phones. Try leaving and rejoining voice.
