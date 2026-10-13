> **Preview SDK - PR #641; separate Voice Messages preview PR #566, not yet released**
> Source: [Serein `7ddd47cade4c`](https://github.com/ViceVerse-cz/Serein/tree/7ddd47cade4ca14bd964abc70f7391f3919f441f).

# Voice and read state

### VoiceSnapshot: the current call

Requires `voice_state`. This is the current active call, not a directory of calls
or everyone in the selected server. An inaccessible or absent call produces an
idle summary: no `channel_id`, phase `idle`, false flags and no participants.

| Wire field | SDK Rust / JSON type | Meaning | Reading from `voice: &VoiceSnapshot` |
| --- | --- | --- | --- |
| `channel_id` | `Option<String>` / string or absent | Channel of the accessible active call; may differ from the selected chat. | `voice.channel_id.as_deref()` |
| `phase` | `String` / string | Host call phase from the table below, at most 64 bytes. Keep an unknown-value fallback. | `voice.phase == "connected"` |
| `muted` | `bool` / boolean | Current account's call mute state. Not a claim about every participant or measured microphone activity. | `voice.muted` |
| `deafened` | `bool` / boolean | Current account's call deafen state. | `voice.deafened` |
| `camera` | `bool` / boolean | Current account's call camera flag. No frames or device details are provided. | `voice.camera` |
| `streaming` | `bool` / boolean | Local screen sharing is busy: starting, active, stopping or retiring. It is not proof that frames are currently being transmitted. | `voice.streaming` |
| `participants` | `Vec<String>` / array of ID strings | At most 64 tracked participant IDs. No per-user voice flags or media are supplied. There is no `truncated` flag, so treat this as a bounded roster. | `voice.participants.len()` |

| `phase` | Meaning in the host |
| --- | --- |
| `idle` | No accessible active call is exposed. |
| `connecting` | Starting the call connection. |
| `connecting_transport` | Connecting to the voice server. |
| `discovering` | Checking the voice network. |
| `opening_audio` | Opening audio devices. |
| `ringing` | The call is ringing. |
| `securing` | Securing the call's audio. |
| `connected` | The voice connection is established. |
| `waiting` | Connected and waiting for others. |
| `failed` | The current call failed. |

### ReadSnapshot: unread and mentions

Requires `read_state`. Read the optional channel and optional unread value before
displaying a conclusion. In particular, unknown does not mean caught up.

| Wire field | SDK Rust / JSON type | Meaning | Reading from `read: &ReadSnapshot` |
| --- | --- | --- | --- |
| `channel_id` | `Option<String>` / string or absent | Selected channel when connected and accessible; otherwise absent. | `read.channel_id.as_deref()` |
| `unread` | `Option<bool>` / boolean or null | `Some(true)`: known unread; `Some(false)`: known read; `None`: unknown or unavailable. | `match read.unread { Some(true) => "Unread", Some(false) => "Read", None => "Unknown" }` |
| `mentions` | `u32` / nonnegative integer | Host's current mention count for the selected channel. Zero when no channel is available; not a list of mentions or a count of all messages. | `read.mentions` |
