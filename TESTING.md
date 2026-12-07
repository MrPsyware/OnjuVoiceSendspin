# Testing

## Configuration and build

Use the local setup in [README.md](README.md) to check the `dev` package with ESPHome 2026.11.2 and Audio Stack v2026.12.0.

```sh
.venv/bin/esphome config config.yaml
.venv/bin/esphome compile config.yaml
```

Before publishing a package change, also validate the Device Builder example from the README in a separate ESPHome config directory. Keep its `github://` package reference and use placeholder credentials and a generated API key. That checks that a clean installation can resolve the package without any files from your checkout. For changes to the import setup, check that Device Builder advertises **Take Control** for a freshly flashed, unmanaged device and that the generated YAML references this repository.

## Hardware checks

Use an Onju Voice connected to Home Assistant with an Assist pipeline and Music Assistant with Sendspin enabled.

- [ ] Boot without Wi-Fi, then connect to Wi-Fi and Home Assistant. The top LEDs progress from an orange pulse to a green pulse, then turn off after connection.
- [ ] Try OK Nabu and Hey Jarvis with their models enabled. Watch for cyan listening, multicolor processing, and a cyan speaking scan. Confirm that the next wake word works after the reply.
- [ ] Power-cycle several times and try a wake word and short command after each cold boot. Watch for intermittent missed wake words or garbled transcriptions, which can indicate a microphone timing issue.
- [ ] Hold the center pad for one second to start Assist, then try another hold to cancel it. In a separate attempt, stay silent for 15 seconds and confirm that Assist times out.
- [ ] Play a known-length track from Music Assistant. The player joins its Sendspin group and the four LEDs fade from dim blue to yellow, left to right. Try a durationless stream and confirm the four LEDs stay dim blue.
- [ ] Tap the center while Sendspin is playing, then tap again. Confirm the active group pauses and resumes. Repeat with a direct HTTP URL sent to the ESPHome media player.
- [ ] Change the volume by tapping and holding either side while music plays. The white volume bar briefly replaces the track progress display. Toggle **Music Playback Light** and check that it controls the track progress display.
- [ ] Run an Assist query or announcement during Sendspin playback. Check that music plays at a lower level during the announcement, recovers afterward, and stays in sync with another Sendspin player. Try waking Assist again during playback and after pausing.
- [ ] Repeat the handoff from Assist back to wake word detection after stopping music. Check ESPHome logs for DMA allocation failures, dropped audio, or repeated Sendspin resynchronization.
- [ ] Set a timer while music is playing. Verify the orange countdown when idle, alternating red pairs on expiry, audible mixing with ongoing music, and dismissal on a center tap.
- [ ] Test alarm clock modes. Confirm a tap snoozes or dismisses as configured, and releasing after a 1–5-second hold dismisses a ringing or snoozed alarm in hold-to-stop mode.
- [ ] Flip the mute switch and verify wake words are ignored until re-enabled. Idle top LEDs stay off in both states.

See the [LED state table in the user manual](MANUAL.md#led-states).
