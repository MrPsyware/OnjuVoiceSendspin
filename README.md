# Onju Voice Sendspin

ESPHome firmware for the [Onju Voice PCB](https://github.com/justLV/onju-voice), a drop-in replacement board for the second-generation Google Nest Mini. It combines a Home Assistant Assist satellite and a synchronized Music Assistant Sendspin player on the same speaker.

This project is adapted from [Ben Klopfenstein’s Onju Voice Satellite](https://github.com/benklop/onju-voice-satellite). It retains the dual-mic ESP-SR front end and shared I²S bus, and adds native Sendspin playback, announcement ducking, track progress on the four top LEDs, and separate touch gestures for music and Assist.

The `dev` branch is for testing ESPHome 2026.11.2 and Audio Stack v2026.12.0, including the Onju microphone timing fix. Use the [main branch](https://github.com/MrPsyware/OnjuVoiceSendspin/tree/main) for the stable package.

## Requirements

- Onju Voice PCB installed in a second-generation Google Nest Mini. [PCB transplant video](https://youtu.be/VaQkc-sgc04) · [Nest Mini disassembly](https://www.ifixit.com/Teardown/Google+Nest+Mini+(2nd+generation)+Teardown/130974)
- ESPHome 2026.11.0 or newer. The local build pins 2026.11.2.
- Home Assistant with an Assist pipeline for voice commands, timers, and announcements.
- Music Assistant 2.10.7 or newer on the stable channel, with its Sendspin player provider for synchronized music. Update Music Assistant before flashing this firmware so it can connect using encrypted Sendspin. [ESPHome October release](https://esphome.io/blog/2026/10/21/esphome-2026-10/) · [Music Assistant Sendspin setup](https://www.music-assistant.io/player-support/sendspin/)

## Install with ESPHome Device Builder

Create a device YAML in ESPHome Device Builder and use the configuration below. Choose a unique `name` for each device. Add the values referenced by `!secret` to your ESPHome `secrets.yaml`. Use a fresh 32-byte Base64 key for `api_encryption_key`, which also authenticates native ESPHome OTA uploads in this example. The key can be generated with `openssl rand -base64 32`.

```yaml
substitutions:
  name: my-onju-voice
  friendly_name: Living Room Voice

packages:
  onju_voice: github://MrPsyware/OnjuVoiceSendspin/esphome/onju-voice.yaml@dev

esphome:
  name_add_mac_suffix: false

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

api:
  encryption:
    key: !secret api_encryption_key

ota:
  - id: !extend onju_ota
    encryption: {}
```

1. With the PCB accessible, hold **BOOT** while connecting it over USB to enter the serial bootloader. Use USB for the first flash or when moving from the old Arduino firmware to ESP-IDF.
2. Compile and install from ESPHome Device Builder. If the board is connected to a different computer, download the compiled factory image and flash it with [ESPHome Web](https://web.esphome.io).
3. Once the device joins Wi-Fi, add it to Home Assistant through the ESPHome integration. A board already flashed with this firmware also advertises this package for ESPHome Device Builder adoption.

For an existing ESP-IDF installation, keep the device name and network credentials. Keep its existing OTA settings for the first upload so the currently running firmware can authenticate it. For later updates, compile and install from Device Builder.

## Build locally

Install `uv`, Git, and CMake. ESPHome downloads the ESP-IDF toolchain on the first build.

```sh
uv venv --python 3.13 .venv
uv pip install --python .venv/bin/python -r requirements.txt
cp -n config.example.yaml config.yaml
cp -n secrets.example.yaml secrets.yaml
```

Fill out your local `secrets.yaml` and set the device name in `config.yaml`. Both files are ignored by Git. The local config uses the same package from this checkout.

```sh
.venv/bin/esphome compile config.yaml
.venv/bin/esphome upload config.yaml --device /dev/ttyACM0
```

Use your board’s serial port for USB. For OTA, pass the running device’s hostname or IP address as `--device`.

## Controls

| Control | Action |
|---------|--------|
| Left or right touch | Decrease or increase volume. Hold to repeat. |
| Center tap | Pause or resume the active Sendspin group or direct HTTP playback. A ringing alarm or timer takes priority. |
| Center hold for one second | Start or cancel Assist. In hold-to-stop alarm mode, release within 1–5 seconds to dismiss a ringing or snoozed alarm. |
| Mute switch | Disable or re-enable wake word detection. |

See the [user manual](MANUAL.md) for music, wake words, timers, alarms, and LED patterns. The [testing guide](TESTING.md) covers configuration, adoption, and hardware checks.

## License and credits

The firmware and adapted documentation are MIT licensed. See [LICENSE](LICENSE). The PCB has [its own license](https://github.com/justLV/onju-voice/blob/master/LICENSE).

- Ben Klopfenstein for the upstream firmware and audio stack fork. [Onju Voice Satellite](https://github.com/benklop/onju-voice-satellite) · [Audio stack fork](https://github.com/benklop/esphome-audio-stack)
- Justin Alvey for the [Onju Voice PCB](https://github.com/justLV/onju-voice).
- Tudor Sandu for the [original Onju Voice satellite config](https://github.com/tetele/onju-voice-satellite).
- Nico Idskov for the [native ESPHome firmware](https://github.com/Idskov/onju-voice-esphome).
- Roy Meissner for [the Onju duplex and software echo cancellation approach](https://github.com/rmeissn).
- n-IA-hane for [`esp_audio_stack` and `esp_afe`](https://github.com/n-IA-hane/esphome-audio-stack).
- Kevin Ahrendt for [microWakeWord](https://github.com/kahrendt), and the Home Assistant, ESPHome, Music Assistant, and Sendspin contributors.
