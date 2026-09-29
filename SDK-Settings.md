> **Preview SDK - PR #465, not yet released**
> Source: [Serein `e4a7c8c524a1`](https://github.com/ViceVerse-cz/Serein/tree/e4a7c8c524a1e0f6eaf1b6b873284ccb8454d2d9).

# Settings

**On this page**

- [LocalSettingsSnapshot: reading preferences](#localsettingssnapshot-reading-preferences)
- [NotificationSettingsSnapshot: device-local notifications](#notificationsettingssnapshot-device-local-notifications)
- [AudioSettingsSnapshot: device audio](#audiosettingssnapshot-device-audio)
- [OwnPresenceSnapshot: your status and activity preference](#ownpresencesnapshot-your-status-and-activity-preference)


### LocalSettingsSnapshot: reading preferences

Requires `local_settings`. These are current local values, not a general settings
object or a guarantee that the latest change has been saved to disk. Changing
them requires a separate `set_local_settings` proposal and the user's Apply.

| Wire field | SDK Rust / JSON type | Meaning and range | Reading from `settings: &LocalSettingsSnapshot` |
| --- | --- | --- | --- |
| `zoom_percent` | `u16` / integer | App zoom percentage, 80 through 150 inclusive; `100` is normal zoom. | `settings.zoom_percent` |
| `sidebar_width` | `u16` / integer | Preferred channel/conversation sidebar width, 190 through 360 logical pixels. A narrow window can constrain actual width. | `settings.sidebar_width` |
| `show_members` | `bool` / boolean | Keep the People/member list visible when the window is wide enough. Does not force a panel into a narrow window. | `settings.show_members` |
| `animate_gifs` | `bool` / boolean | Automatically animate visible GIFs. | `settings.animate_gifs` |
| `hide_media_links` | `bool` / boolean | Hide standalone image/GIF links when their media preview is displayed. It does not hide the image itself. | `settings.hide_media_links` |
| `smooth_scrolling` | `Option<bool>` / boolean or absent | Animate scrolling; absent on older hosts, distinct from disabled. | `settings.smooth_scrolling` |
| `scroll_speed_percent` | `Option<u16>` / integer or absent | Scroll speed, 25 through 300 inclusive; `100` is normal speed. Absent on older hosts. | `settings.scroll_speed_percent` |

Current hosts supply both scrolling fields. The SDK can decode older JSON
snapshots without them; use `None` to show unavailable controls. Adding fields
is not Rust struct-literal source compatibility: use the current fields when
constructing a snapshot. See [reading patches](SDK-Outputs-and-Actions#change-local-reading-settings).

### NotificationSettingsSnapshot: device-local notifications

Requires the separate `notification_settings` grant. Read
`app.notification_settings.as_ref()` before inspecting fields: the whole group
is absent without consent and on older hosts, not a set of disabled values.
These are current device-local preferences, not Discord account, server or
channel notification settings. They contain no cue audio or notification content.
They share the overall 64-KiB snapshot limit and do not fetch data.

| Wire field | SDK Rust / JSON type | Meaning | Reading from `settings: &NotificationSettingsSnapshot` |
| --- | --- | --- | --- |
| `new_message` | `bool` / boolean | Enable the new-message sound. | `settings.new_message` |
| `current_channel` | `bool` / boolean | Enable the current-channel message sound. | `settings.current_channel` |
| `incoming_ring` | `bool` / boolean | Enable incoming-call ringing. | `settings.incoming_ring` |
| `outgoing_ring` | `bool` / boolean | Enable outgoing-call ringing. | `settings.outgoing_ring` |
| `disable_sounds` | `bool` / boolean | Master sound disable; preserves individual cue choices. | `settings.disable_sounds` |
| `unread_badge` | `bool` / boolean | Enable the unread badge. | `settings.unread_badge` |
| `mute` | `bool` / boolean | Enable the mute cue. | `settings.mute` |
| `unmute` | `bool` / boolean | Enable the unmute cue. | `settings.unmute` |
| `deafen` | `bool` / boolean | Enable the deafen cue. | `settings.deafen` |
| `undeafen` | `bool` / boolean | Enable the undeafen cue. | `settings.undeafen` |
| `camera_on` | `bool` / boolean | Enable the camera-on cue. | `settings.camera_on` |
| `screen_share_on` | `bool` / boolean | Enable the screen-share-on cue. | `settings.screen_share_on` |
| `user_join` | `bool` / boolean | Enable the participant-join cue. | `settings.user_join` |
| `user_leave` | `bool` / boolean | Enable the participant-leave cue. | `settings.user_leave` |
| `volume` | `u8` / integer | Sound volume, 0 through 100 inclusive; zero silences sounds. | `settings.volume` |

Changing values requires a [`set_notification_settings` proposal and Apply](SDK-Outputs-and-Actions#change-device-local-notification-settings).
A snapshot is not proof that the latest change has reached disk. The `settings`
app event invalidates both reading and notification snapshots; declare `app_events`
to observe it and retain the respective grant to receive each group. Older hosts
reject manifests requesting the new capability before executing a handler.

### AudioSettingsSnapshot: device audio

The `audio_settings` grant allows reading these device preferences and proposing
changes through `AppAction::SetAudioSettings`. No device enumeration, microphone
test or raw audio is exposed. Fields describe the **effective** processing preset;
editing a processing field switches to Custom through the native settings path.

| Wire field | Rust / JSON type | Meaning |
| --- | --- | --- |
| `input_percent`, `output_percent` | `u16` / integer | Input/output gain, 0 through 200. |
| `push_to_talk` | `bool` / boolean | Whether push to talk is enabled. |
| `input_profile` | `String` / string | `voice_isolation`, `studio`, or `custom`. |
| `suppression` | `String` / string | `off`, `rnnoise`, `webrtc`; `auto` or `deepfilternet` in PR #471; `plugin` in PR #466. Selected mode, not Auto’s current engine; see preview scope below. |
| `suppression_level` | `u8` / integer | Suppression strength, 0 through 3. Auto/DeepFilterNet use maximum attenuation of 6/12/24/100 dB; WebRTC uses low/moderate/high/very high. RNNoise and Off ignore this field. |
| `echo_cancellation`, `automatic_gain` | `bool` / boolean | Effective processing options. |
| `sensitivity_db` | `Option<i16>` / integer or null | Threshold from -80 through 0 dBFS; null means open microphone. |

Read `input.app.as_ref().and_then(|app| app.audio_settings.as_ref())` before
accessing the fields. The group is absent on an older host or without its grant;
an absent group does not imply default audio settings. Changes invalidate the
existing `settings` app event when subscribed with `app_events`.

> **DeepFilterNet suppression: Preview SDK — [PR #471](https://github.com/ViceVerse-cz/Serein/pull/471), not yet released.**
> Source: [Serein `cd35f10845ec`](https://github.com/ViceVerse-cz/Serein/blob/cd35f10845ec7cb416065f1617317e4e9aaac61f/docs/extension-sdk-reference.md).

This preview is independent of the native DSP plugin preview below.

**Preview:** Voice Isolation now selects `auto` at strength 2. Auto measures
DeepFilterNet headroom with synthetic audio when a call or microphone test starts;
it can use RNNoise if processing is too slow. This snapshot exposes neither probe
measurements nor microphone data. Reading settings does not initialize a model,
run a probe or start capture. The existing string fields and ABI are unchanged;
older hosts reject the two new mode values in patches. Handle unknown strings
when displaying settings from a newer host.

> **Native DSP suppression: Preview SDK - [PR #466](https://github.com/ViceVerse-cz/Serein/pull/466), not yet released.**
> Source: [Serein `94cc60fdf04b`](https://github.com/ViceVerse-cz/Serein/blob/94cc60fdf04b206de23f85eef37dc91370f66f44/docs/extension-sdk-reference.md).

`plugin` selects an externally installed native DSP library. The snapshot reports
the selected mode, not whether that library loaded successfully. If unavailable,
Echo bypasses suppression and returns a microphone processing error. In this
draft the unchanged worker stops the call/preview on that error; continuous
Off fallback remains blocked on worker recovery.
The Wasm SDK exposes neither the native library nor raw audio.

### OwnPresenceSnapshot: your status and activity preference

The `account_control` grant allows reading this group and proposing own-account
changes. This is the current local choice, not proof that Discord has accepted
or publicly displayed it. It contains no detected process names or activity list.

| Wire field | Rust / JSON type | Meaning |
| --- | --- | --- |
| `status` | `String` / string | `online`, `idle`, `dnd`, or `invisible`. |
| `custom_status` | `String` / string | Your status text, at most 128 characters/512 UTF-8 bytes; empty means none. |
| `expires_at_ms` | `Option<u64>` / integer or absent | Local Unix expiry in milliseconds; absent means no expiry. |
| `share_game_activity` | `bool` / boolean | Whether local detected-game activity sharing is enabled. This is separate from the server-side account setting. |

Read `input.app.as_ref().and_then(|app| app.own_presence.as_ref())`. As with
audio settings, this optional group is absent without its grant or on older
hosts. Local changes invalidate the existing `settings` event; no new background
write surface is introduced.

This complete synthetic input shows both groups:

```json
{
  "action": "show",
  "app": {
    "audio_settings": {
      "input_percent": 100, "output_percent": 100, "push_to_talk": false,
      "input_profile": "voice_isolation", "suppression": "auto",
      "suppression_level": 2, "echo_cancellation": true,
      "automatic_gain": true, "sensitivity_db": -55
    },
    "own_presence": {
      "status": "online", "custom_status": "Reviewing a release",
      "share_game_activity": false
    }
  }
}
```
