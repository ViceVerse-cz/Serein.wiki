> **Preview SDK - PR #402, not yet released**
> Source: [Serein `e761bf0c2fdf`](https://github.com/ViceVerse-cz/Serein/tree/e761bf0c2fdf1533a43ed3774771ca65c7fba19d).

# Settings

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
