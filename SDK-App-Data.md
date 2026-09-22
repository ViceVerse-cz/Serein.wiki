> **Preview SDK - [PR #373](https://github.com/ViceVerse-cz/Serein/pull/373), not yet released**
> Source: [Serein `e1a403b17c47`](https://github.com/ViceVerse-cz/Serein/tree/e1a403b17c472ed6d5ce2b5060d804ec998cba18).

# App data

Read app data through `AppInvocation.app`. The host copies only bounded,
already-loaded state. Reading a group does not fetch history, discover guild
members, join a call or issue a network request. Each group requires its own
capability. A group may still be absent after consent because its data is
unavailable, disconnected, inaccessible or not fresh enough.

### IDs, absence and partial data

Channel, guild, message and user IDs are decimal **strings**, such as `"100"`.
They represent nonzero `u64` values, use at most 20 bytes, and must not be treated
as ordinary JSON numbers: some languages lose precision for large numeric IDs.
Keep them as strings when comparing or returning them in a host proposal.

| Value | How to interpret it |
| --- | --- |
| Missing optional group, such as no `timeline` | No data was supplied. Do not infer that the channel has no messages. |
| `"items": []` or `"messages": []` | The group exists, but contains no eligible rows in this snapshot. Check `truncated` too. |
| `"truncated": true` | The list is known to be partial because of loading state, missing rows or host limits. |
| `"truncated": false` | The host did not mark this snapshot partial. It still is not a promise of a complete service-wide directory or history. |
| `"unread": null` | The read state is unknown; this differs from `false`. |
| `"content": ""` | Known empty text, which is valid for a message containing other content. |

The SDK maps an omitted optional field and explicit JSON `null` to `None`.
Most new optional fields are omitted by the host. `ReadSnapshot.unread` is the
exception: unknown unread state is serialized as `null`.

The complete app snapshot is at most 64 KiB serialized. The collector also has
budgets including item overhead: 12 KiB for channels, 24 KiB for timeline, and
8 KiB each for members and presence. A list may reach its byte budget before its
item limit. These limits do not guarantee that every handler fits the sandbox's
fuel budget; parsing and your own processing also consume fuel.

### AppSnapshot: choose the group you need

For the examples below, `app` is a borrowed `AppSnapshot`. Each field is an
`Option<T>` in Rust and an object when present in JSON.

| Wire field | SDK Rust type | Required capability and availability | Reading it |
| --- | --- | --- | --- |
| `context` | `Option<AppContextSnapshot>` | `app_context`; current account and connection summary. Can remain available while disconnected. | `app.context.as_ref()` |
| `channels` | `Option<ChannelDirectorySnapshot>` | `channel_directory`; Gateway connected. Only loaded channels the user can view; a selected channel known to be unavailable is excluded. | `app.channels.as_ref().map(\|group\| group.items.len())` |
| `timeline` | `Option<TimelineSnapshot>` | `timeline`; selected text-capable conversation, connected, readable history and fresh timeline. | `app.timeline.as_ref()` |
| `members` | `Option<MembersSnapshot>` | `members`; connected, accessible selected conversation with a fresh loaded member list, or loaded DM/group-DM recipients. | `app.members.as_ref()` |
| `presence` | `Option<PresenceSnapshot>` | `presence`; the same selected member/recipient scope, using only known status entries. | `app.presence.as_ref()` |
| `voice` | `Option<VoiceSnapshot>` | `voice_state`; current call summary, or an idle summary when there is no accessible active call. The call may be in a different channel from the selected chat. | `app.voice.as_ref()` |
| `read_state` | `Option<ReadSnapshot>` | `read_state`; selected-channel summary. The group can exist with no channel and unknown unread state. | `app.read_state.as_ref()` |
| `settings` | `Option<LocalSettingsSnapshot>` | `local_settings`; the five current local reading/layout preferences. | `app.settings.as_ref()` |

On disconnect, the collector omits the directory, timeline, members and presence.
It also removes the selected channel from context and read state. Account,
settings and independently available voice state may remain. A known inaccessible
channel is not exposed through the selected-channel groups. Active private
conversations remain eligible when the user has access and grants the relevant
read capability.

### AppContextSnapshot: current account and selected chat

These fields need `app_context`. In the reading examples, `context` is the
borrowed group.

| Wire field | SDK Rust / JSON type | Meaning and presence | Reading it |
| --- | --- | --- | --- |
| `connected` | `bool` / boolean | Whether the app's Gateway connection is connected. It is not a guarantee that history is loaded or voice is connected. | `context.connected` |
| `user` | `Option<UserSnapshot>` / object or absent | Current account's user label and ID, when available. | `context.user.as_ref().map(\|user\| user.id.as_str())` |
| `channel` | `Option<ChannelSnapshot>` / object or absent | Selected chat/channel when connected and accessible. Missing on Home, disconnect or known access loss. | `context.channel.as_ref().map(\|channel\| channel.name.as_str())` |

### UserSnapshot and ChannelSnapshot: shared identity objects

These objects inherit the grant and scope of their containing group. For example,
`timeline` grants message-author labels; it does not also require `members`.
Names are labels, not stable identifiers or complete profiles. The desktop
removes control characters, keeps at most 128 UTF-8 bytes, and substitutes
`Unnamed` if the resulting label is blank. The wire validator allows at most
256 bytes; authors should not depend on a fixed display-name length.

| User wire field | SDK Rust / JSON type | Meaning | Reading from `user: &UserSnapshot` |
| --- | --- | --- | --- |
| `id` | `String` / string | Required user or message-author ID. | `user.id.as_str()` |
| `name` | `String` / string | Required host-supplied display label. No avatar, roles, nickname record or credentials accompany it. | `user.name.as_str()` |

| Channel wire field | SDK Rust / JSON type | Meaning | Reading from `channel: &ChannelSnapshot` |
| --- | --- | --- | --- |
| `id` | `String` / string | Required channel ID. | `channel.id.as_str()` |
| `guild_id` | `Option<String>` / string or absent | Server ID when this is a guild channel. Normally absent for direct conversations. | `channel.guild_id.as_deref()` |
| `name` | `String` / string | Required host-supplied channel label. | `channel.name.as_str()` |
| `kind` | `u8` / integer | Service channel-type number carried by the host. Its presence does not mean every operation is supported for that type. | `channel.kind == 1` |

The host recognizes these channel kinds. Keep a fallback for other `u8` values;
the snapshot contract does not reject an otherwise valid unknown kind.

| `kind` | Meaning |
| --- | --- |
| `0` | Server text channel |
| `1` | Direct message |
| `2` | Server voice channel, which can also have a text conversation |
| `3` | Group direct message |
| `4` | Server category |
| `5` | Announcement channel |
| `10` | Announcement-channel thread |
| `11` | Public thread, including a forum/media post |
| `12` | Private thread |
| `13` | Stage channel; shown as unimplemented by the native channel list |
| `14` | Directory channel; shown as unimplemented by the native channel list |
| `15` | Forum container |
| `16` | Media container |

### ChannelDirectorySnapshot: loaded channel list

Requires `channel_directory`. Visibility does not imply permission to read a
channel's message history, and the directory is not a list of every channel on
Discord. In the examples, `directory` is the borrowed group.

| Wire field | SDK Rust / JSON type | Meaning | Reading it |
| --- | --- | --- | --- |
| `items` | `Vec<ChannelSnapshot>` / array | Up to 100 distinct loaded, visible channel records, further limited by the byte budget. No stable sorting contract is promised. | `directory.items.iter().find(\|channel\| channel.id == "100")` |
| `truncated` | `bool` / boolean | The collector stopped because a list or byte limit was reached. | `directory.truncated` |

### TimelineSnapshot and MessageSnapshot: loaded messages

Requires `timeline`. Messages belong to the selected, fresh, readable
conversation. The host takes up to 50 eligible recent rows from the loaded
window and returns them in timeline order. This may be a window around an old
message rather than the latest service history. Deleted and ephemeral text is
excluded even when a separate host feature retains deleted rows.

| Timeline wire field | SDK Rust / JSON type | Meaning | Reading from `timeline: &TimelineSnapshot` |
| --- | --- | --- | --- |
| `channel_id` | `String` / string | Conversation shared by every message in this group. | `timeline.channel_id.as_str()` |
| `messages` | `Vec<MessageSnapshot>` / array | Up to 50 loaded, eligible messages. An empty array is valid. | `timeline.messages.last()` |
| `truncated` | `bool` / boolean | More history may exist, the loaded window has boundaries, or rows were omitted by size/item limits. | `timeline.truncated` |

| Message wire field | SDK Rust / JSON type | Meaning | Reading from `message: &MessageSnapshot` |
| --- | --- | --- | --- |
| `id` | `String` / string | Required message ID; use the containing timeline's `channel_id` for navigation. | `message.id.as_str()` |
| `author` | `UserSnapshot` / object | Required author ID and bounded label. | `message.author.name.as_str()` |
| `content` | `String` / string | Loaded message text, possibly empty. Markdown/mention syntax remains text; this is not rendered HTML or a full message object. | `message.content.chars().count()` |
| `attachment_count` | `u16` / integer | Count of attachment records in the loaded message. No attachment URLs, bytes or names are supplied. | `message.attachment_count > 0` |
| `edited` | `bool` / boolean | Whether the loaded message is marked edited. No timestamp or edit history is provided. | `message.edited` |

The current collector skips a whole message when its content exceeds 4 KiB of
UTF-8 and sets `truncated`; it does not shorten the message. The wire validator
allows up to 16 KiB per message, matching the separate message-event content
ceiling. Do not assume all valid wire-sized messages appear in desktop snapshots.

### MembersSnapshot: loaded people in this conversation

Requires `members`. Guild entries come from the fresh, loaded member-list rows
for the selected channel. Direct conversations use their loaded recipients when
no such member list is present. This is not a server member search or full roster.

| Wire field | SDK Rust / JSON type | Meaning | Reading from `members: &MembersSnapshot` |
| --- | --- | --- | --- |
| `channel_id` | `String` / string | Selected conversation to which this list belongs. | `members.channel_id.as_str()` |
| `items` | `Vec<UserSnapshot>` / array | Up to 100 distinct known user labels and IDs. No member roles or permission records are included. | `members.items.iter().map(\|user\| user.name.as_str())` |
| `truncated` | `bool` / boolean | Loaded rows do not cover the host's known member count, or a size/item limit was reached. | `members.truncated` |

### PresenceSnapshot and PresenceEntry: known status only

Requires `presence`, independently of `members`. Entries are drawn from the
selected fresh member-list scope or known statuses of loaded DM recipients.
No custom status text, activities or desktop/mobile session details are exposed.
A user with no entry has unknown/unsupplied presence, not necessarily offline.

| Group wire field | SDK Rust / JSON type | Meaning | Reading from `presence: &PresenceSnapshot` |
| --- | --- | --- | --- |
| `items` | `Vec<PresenceEntry>` / array | Up to 100 distinct user/status pairs. Users with unknown status are omitted. | `presence.items.iter().find(\|entry\| entry.user_id == "300")` |
| `truncated` | `bool` / boolean | Entries may be incomplete because of member coverage or size/item limits. `false` still does not prove every person's status is known. | `presence.truncated` |

| Entry wire field | SDK Rust / JSON type | Meaning | Reading from `entry: &PresenceEntry` |
| --- | --- | --- | --- |
| `user_id` | `String` / string | User whose known status is reported. | `entry.user_id.as_str()` |
| `status` | `String` / string | Current producer values: `online`, `idle`, `dnd` (Do Not Disturb), or `offline`. Bounded to 32 bytes; handle future strings without failing. | `entry.status == "online"` |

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

### LocalSettingsSnapshot: five reading preferences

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

### Example: read a snapshot without confusing unknown with zero

Declare `show` as a `panel` action and request `app_context`, `timeline` and
`read_state`. This handler displays only bounded summaries. It does not save
conversation content, fetch anything or propose a host action. The event guard
also makes it safe if you later add an `app_event` action.

```rust
use serein_extension_sdk::{AppInvocation, AppOutput, Element, Output};

fn handle(input: AppInvocation) -> AppOutput {
    if input.app_event.is_some() || input.message_event.is_some()
        || input.invocation.action != "show"
    {
        return AppOutput::default();
    }
    let text = match input.app.as_ref() {
        None => "App data is unavailable.".into(),
        Some(app) => {
            let channel = app.context.as_ref()
                .and_then(|context| context.channel.as_ref())
                .map_or("No accessible chat selected", |channel| channel.name.as_str());
            let messages = match app.timeline.as_ref() {
                Some(timeline) => format!("{} loaded messages{}",
                    timeline.messages.len(),
                    if timeline.truncated { " (partial)" } else { "" }),
                None => "Timeline unavailable".into(),
            };
            let unread = match app.read_state.as_ref().and_then(|read| read.unread) {
                Some(true) => "Unread",
                Some(false) => "Read",
                None => "Read state unknown",
            };
            format!("{channel}\n{messages}\n{unread}")
        }
    };
    AppOutput {
        output: Output { panel: vec![Element::Text { text }], ..Default::default() },
        ..Default::default()
    }
}

serein_extension_sdk::export!(handle);
```
