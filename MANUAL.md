# Onju Voice Sendspin User Manual

Detailed guides for the Onju Voice ESPHome firmware. For installation and project overview, see [README.md](README.md).

## Table of Contents

- [Installation Notes](#installation-notes)
- [Wake Words](#wake-words)
- [Voice Commands](#voice-commands)
- [Alarm Clock](#alarm-clock)
- [Voice Alarm Scheduling](#voice-alarm-scheduling)
- [Timers](#timers)
- [Music Streaming](#music-streaming)
- [Firmware Updates](#firmware-updates)
- [Touch Controls](#touch-controls)
- [LED States](#led-states)

## Installation Notes

Use the [Device Builder package example and USB flash instructions](README.md#install-with-esphome-device-builder). ESPHome compiles a device image using your own configuration and credentials. After flashing and joining Wi-Fi, an unmanaged device advertises the GitHub package to ESPHome Device Builder for adoption.

If normal Wi-Fi fails, the fallback access point uses the configured friendly name. Connect to it and open `http://192.168.4.1` to update Wi-Fi settings. The port 80 web interface can accept a compiled OTA image.

## Wake Words

The firmware ships with two on-device wake word models: **"OK Nabu"** and **"Hey Jarvis"**. Both are loaded simultaneously — whichever is detected first triggers the voice pipeline.

### Selecting wake words in Home Assistant

Each Onju Voice device exposes two wake word slots in the HA device page. Open **Settings → Devices → [your device] → Configure** and use the **Wake word** and **Wake word 2** dropdowns to select which models are active.

Set a slot to "No wake word" to disable it.

### Adding or removing models

Wake word models are defined in the `micro_wake_word` section of the YAML config:

```yaml
micro_wake_word:
  models:
    - model: okay_nabu
    - model: hey_jarvis
```

To change available models, edit the `models` list. ESPHome includes several built-in models (`okay_nabu`, `hey_jarvis`, `hey_mycroft`, `alexa`, etc.). See the [microWakeWord documentation](https://esphome.io/components/micro_wake_word.html) for the full list and instructions for training custom models.

> **Note:** Each additional model increases memory usage and slightly reduces detection accuracy. Two models is a good balance for the ESP32-S3.

### Wake word controls

The **Use Wake Word** switch in Home Assistant and the hardware mute switch control wake word detection. The top LEDs stay off during idle wake word detection and light up when Assist starts listening to a command.

On the Home Assistant device page, **Wake Word Confidence** sets the on-device detection threshold for both models. It defaults to 97% and saves across reboots. Changes apply live after a brief pause in detection. If 97% misses your wake word in a quiet room, try 92%. Lower values make detection easier and can trigger Assist unintentionally.

## Voice Commands

The Onju Voice works with Home Assistant's voice assistant pipeline. After the wake word is detected, speak your command — the device streams audio to HA for processing.

### What works natively

Everything supported by your HA conversation agent:

- **Timers**: "Set a timer for 5 minutes", "Cancel the timer", "How much time is left?"
- **Device control**: "Turn on the kitchen lights", "Set the thermostat to 22 degrees"
- **Conversation**: Whatever your configured LLM/conversation agent supports

### What requires extra setup

- **Alarm scheduling**: "Set alarm to 7:30" — requires HA-side configuration. See [Voice Alarm Scheduling](#voice-alarm-scheduling).

### Follow-up conversation

Hold the center touch pad for one second to start Assist without saying the wake word. Hold again during an active session to cancel. When Assist is listening, it times out after 15 seconds without a completed utterance.

## Alarm Clock

The Onju Voice has a built-in alarm clock with NVS persistence (survives power loss).

### Entities

| Entity | Type | Description | Default |
|--------|------|-------------|---------|
| Alarm Enabled | Switch | Arm/disarm the alarm | Off |
| Alarm Hour | Number (0–23) | Hour in 24h format | 7 |
| Alarm Minute | Number (0–59) | Minute | 0 |
| Alarm Snooze Minutes | Number (1–30) | Snooze duration | 9 |
| Alarm Tone | Select | Alarm sound (10 tones) | Classic Alarm |
| Alarm Dismiss Mode | Select | How to stop the alarm | Touch = snooze, voice = stop |
| Alarm Status | Text sensor | Current state | idle |

### Setting the alarm

**Via HA UI:** Set the hour and minute, then toggle Alarm Enabled on. The device confirms with a green LED flash.

**Via service call:** Call `esphome.<device>_set_alarm` with `hour` and `minute` parameters. This automatically enables the alarm.

**Cancel:** Toggle Alarm Enabled off, or call `esphome.<device>_cancel_alarm`.

### Dismiss modes

| Mode shown in Home Assistant | Center tap | Center hold (release after 1–5 seconds) |
|------------------------------|------------|------------------------------------------|
| Touch = snooze, voice = stop | Snooze | — |
| Touch = snooze, hold = stop | Snooze | Dismiss a ringing or snoozed alarm |
| Touch = stop | Dismiss | — |

The first mode retains its upstream label. Use the Home Assistant **Alarm Enabled** switch or the `cancel_alarm` action to cancel the alarm from Home Assistant.

### Tones

Classic Alarm, Gentle Rise, Morning Melody, Reveille, Crazy Rooster, Midnight Driveby, Angry Wasp, Funeral March, Drunk Clown, Samba Wake.

### Status sensor

The `Alarm Status` text sensor reports the current state:

| State | Meaning |
|-------|---------|
| `idle` | No alarm set |
| `set:HH:MM` | Alarm armed for HH:MM |
| `ringing` | Alarm is firing |
| `snoozed:HH:MM` | Snoozed, will ring again at HH:MM |

### Priority behavior

When the alarm fires, it takes priority over everything:
- Stops the voice assistant if active
- Dismisses any ringing timer alarm
- Stops media playback
- Wake word detection is paused during the alarm

## Voice Alarm Scheduling

Voice timers use Home Assistant’s built-in timer intents. The custom sentences below call this firmware’s alarm clock actions.

### The workaround: HA custom sentences + intent scripts

You can bridge voice commands to the ESPHome alarm services using HA's custom sentence and intent_script features.

**Step 1: Create a custom sentence file**

Create `custom_sentences/en/onju_alarm.yaml` in your HA config directory:

```yaml
language: "en"
intents:
  SetOnjuAlarm:
    data:
      - sentences:
          - "set [the] alarm to {hour}:{minute}"
          - "set [the] alarm for {hour}:{minute}"
          - "wake me [up] at {hour}:{minute}"
  CancelOnjuAlarm:
    data:
      - sentences:
          - "cancel [the|my] alarm"
          - "turn off [the|my] alarm"
          - "disable [the|my] alarm"
```

> **Note:** Replace `en` with your language code for other languages. See [HA custom sentences docs](https://www.home-assistant.io/voice_control/custom_sentences/) for the sentence template syntax.

**Step 2: Add intent scripts to `configuration.yaml`**

```yaml
intent_script:
  SetOnjuAlarm:
    action:
      - action: esphome.onju_voice_XXXX_set_alarm
        data:
          hour: "{{ hour | int }}"
          minute: "{{ minute | int }}"
    speech:
      text: "Alarm set for {{ hour }}:{{ '%02d' | format(minute | int) }}"
  CancelOnjuAlarm:
    action:
      - action: esphome.onju_voice_XXXX_cancel_alarm
    speech:
      text: "Alarm cancelled"
```

Replace `onju_voice_XXXX` with your device's actual service name (find it under **Developer Tools → Actions** in HA).

**Step 3: Restart Home Assistant**

Reload or restart HA to pick up the new sentences and intent scripts.

### Limitations

- The custom sentence templates above use 24-hour format (`{hour}:{minute}`). Supporting natural phrases like "set alarm for 6 AM" requires more complex sentence templates with AM/PM slot handling.
- Each Onju Voice device has its own service name, so multi-device setups need separate intent scripts or templated service calls.

## Timers

Voice timers are natively supported by the HA voice assistant — no extra configuration needed.

### Usage

Just say: "Set a timer for 5 minutes", "Cancel the timer", "How much time is left?", "Pause the timer".

### LED countdown

While a timer is running, the LEDs show an orange progress bar that shrinks as time passes. Toggle this with the **Timer LED Countdown** switch.

### Timer tone

The alarm sound when a timer expires is configurable via the **Timer Tone** select entity. The same 10 tones as the alarm clock are available.

### Dismissing

Tap the center touch pad to dismiss a ringing timer. To cancel a timer that is still counting down, ask Assist to cancel it.

### Status sensor

The `Timer Status` text sensor reports:

| State | Meaning |
|-------|---------|
| `idle` | No active timers |
| `active:MM:SS` | Timer running, MM:SS remaining (shortest timer shown) |
| `ringing` | Timer expired, alarm sounding |

## Music Streaming

Enable the [Sendspin player provider in Music Assistant](https://www.music-assistant.io/player-support/sendspin/) and select the discovered Onju Voice player. Group it with other Sendspin players in Music Assistant for synchronized playback. A center tap controls play or pause for the active group.

The ESPHome media player in Home Assistant also accepts direct HTTP audio and Assist announcements. A center tap controls the direct HTTP stream while that stream is playing or paused.

### Duplex playback and announcement ducking

The shared 48 kHz I²S bus keeps both microphones and the speaker available during music. The two microphones feed ESP-SR for speech enhancement and acoustic echo cancellation. Loud music can still mask a wake word. Hold the center pad to start Assist if it misses.

Assist TTS and other announcements use a separate HTTP source in the 48 kHz mixer. Music ducks by 18 dB during the announcement and returns to its prior level with a 600 ms fade after the announcement drains. RTTTL alerts use another mixer input, so timer alerts can sound over music. Wake word detection resumes after the voice session and its announcement finish.

The package pins Audio Stack v2026.12.0 and sets `rx_data_delay: pos_edge` to align the SPH0645 microphone samples across audio session starts. The mixer and media source task stacks, Sendspin decode memory, and the echo-cancellation reference ring use PSRAM to reduce internal RAM pressure. [Audio Stack release notes](https://github.com/n-IA-hane/esphome-audio-stack/releases/tag/v2026.12.0)

### Music playback light

With **Music Playback Light** enabled, the four top LEDs fade from dim blue to yellow from left to right during Sendspin playback. Each LED covers one quarter of the track. Direct HTTP playback and streams without a known duration show four dim blue LEDs.

## Firmware Updates

Updates go through ESPHome Dashboard (compile + OTA) after the first USB flash.

The device also runs a web server on port 80. Open the device IP in a browser to upload an `.ota.bin` if you have one.

Upgrading from tetele's Arduino config needs a USB flash: ESP-IDF cannot OTA over the old Arduino partition layout.

## Touch Controls

| Control | Action | Context |
|---------|--------|---------|
| Left touch | Volume down | Hold to repeat |
| Right touch | Volume up | Hold to repeat |
| Center tap | Snooze or dismiss | Alarm ringing |
| Center tap | Dismiss | Timer ringing |
| Center tap | Pause or resume | Active Sendspin group or direct HTTP playback |
| Center hold for one second | Start or cancel Assist | Home Assistant connected |
| Center hold, release after 1–5 seconds | Dismiss | Alarm ringing or snoozed in hold-to-stop mode |
| Mute switch | Disable or re-enable wake word detection | Hardware switch |

A ringing alarm takes priority over a ringing timer. Both take priority over playback and Assist gestures.

## LED States

| Color | Effect | Meaning |
|-------|--------|---------|
| Orange | Slow pulse | Booting or connecting to Wi-Fi |
| Green | Pulse | Connected to Wi-Fi, waiting for Home Assistant |
| Cyan | Outer LEDs, then inner LEDs, then steady | Listening to your command |
| Multicolor | Random colors across the LEDs | Processing |
| Cyan | Scan | Playing an announcement or Assist response |
| Dim blue to yellow | Track progress or steady dim blue for streams without duration | Playing media |
| Orange | Proportional bar | Timer countdown |
| Red | Alternating outer and inner pairs | Timer ringing |
| Red | Fast blink | Alarm clock ringing |
| Green | Flash | Alarm confirmed or snoozed |
| White | Proportional bar | Volume level for two seconds after adjustment |
| Off | — | Idle, including idle wake word detection |

The volume display has priority, followed by the alarm clock, ringing timer, voice pipeline, playback or announcement, then timer countdown.
