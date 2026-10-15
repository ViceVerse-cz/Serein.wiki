> **Preview SDK - PR #641; separate Voice Messages preview PR #566, not yet released**
> Source: [Serein `7ddd47cade4c`](https://github.com/ViceVerse-cz/Serein/tree/7ddd47cade4ca14bd964abc70f7391f3919f441f).

# API and security reference

**On this page**

  - [Capability reference](#capability-reference)
- [ABI version 1](#abi-version-1)
- [Resource and privacy limits](#resource-and-privacy-limits)


### Capability reference

Each capability is independent and requires user consent. An update requests
renewed consent; adding a read grant does not grant commands. The SDK currently
supports 54 capabilities, with at most 64 distinct declarations per manifest.

> **Preview SDK — PR #411, not yet released.** `channel_control`,
> `server_control`, `role_control`, `moderation_control` and `media_control`, plus
> the reply, sticker and forward operations under `message_send`, require a host
> built from this branch.

| Capability | Granted behavior | Scope / confirmation |
| --- | --- | --- |
| `selected_message` | Read selected message text | A user-invoked `message` action only |
| `composer` | Read the current draft and propose replacement | A `composer` action; replacement requires Apply |
| `storage` | Read/replace one opaque local UTF-8 value | Per-account/plugin; 1 MiB disk limit and 256 KiB invocation budget |
| `openrouter_auto_reply` | Host-managed OpenRouter replies in selected private conversations | Preview; explicit native DM allowlist, key and Start; no Wasm messages/keys/network; starts paused each session. Separate [PR #671 preview](SDK-Outputs-and-Actions#openrouter-auto-replies-preview); requires that host/SDK. |
| `api_proxy` | Configure the Discord REST API HTTP/HTTPS proxy | Preview; device-wide, available before login; only `storage` may accompany this grant; no account data, Gateway, CDN or calls |
| `rich_presence` | Contribute one bounded custom activity and restore it during activation | Preview; explicit panel/activation actions only; separate activity-sharing preference; revoked on disable/account change |
| `deleted_messages` | Enable host retention of already-loaded deleted messages | Activation only; bounded session memory, no deleted text sent to Wasm |
| `image_compression` | Configure host-owned photo compression | Explicit grant; activation/panel output only. No file paths or bytes enter Wasm. New selected JPEG/opaque static PNG photos may become smaller JPEGs. |
| `image_sharing` | Legacy compatibility capability | Activation output still validates, but emoji/sticker image fallback is now built in and cannot be controlled by a plugin |
| `voice_messages` | Separate PR #566 preview; unavailable in this host | On that preview host, panel/activation settings only; capture and Send require native user actions; no microphone or audio access in Wasm |
| `appearance` | Return a bounded declarative theme overlay | Native colors/control metrics; no arbitrary drawing |
| `message_events` | Observe live create/update/delete events | Active accessible conversation; bounded best-effort delivery |
| `app_context` | Read connection, current user and selected channel | Current session, optional fields |
| `account_profile` | Read the current account's loaded avatar hash and own profile | Connected; optional display name, bio and pronouns; no credentials/connections |
| `guild_directory` | Read loaded joined servers | At most 100 names/IDs/icon hashes; no fetch |
| `channel_details` | Read selected-channel metadata, recipients and permission summary | Fresh accessible channel; at most 32 recipients; last-message ID/count require history access |
| `data_events` | Opt into fifteen granted app-data invalidation reasons | Requires `app_events` plus each reason's read grant |
| `channel_directory` | Read accessible cached channels | At most 100; partial directory, no fetch |
| `message_content` | Read loaded embed text, sticker labels, reply/forward markers and poll availability | Fresh readable selected timeline; 10 messages/8 KiB; no media URLs/bytes or poll details |
| `forum_data` | Read resident accessible child threads/posts and known flags | Selected readable parent/thread; 10 posts/6 KiB; no archive fetch or tags |
| `conversation_activity` | Read current typing IDs and a loaded pin page | Selected readable conversation; 8 typing IDs/20 pin IDs/2 KiB; no fetch |
| `channel_metadata` | Read loaded guild channel topic/category/thread metadata and permission decisions | Fresh readable selected guild channel; unknown remains optional; 6 KiB; no settings fetch |
| `member_details` | Read loaded guild member nicknames, role labels and matching server profile | Fresh selected member pane; 20 members/32 role IDs each/32 catalog roles; 6 KiB; no fetch |
| `message_details` | Read loaded message metadata: replies, mentions, attachment labels and reaction counts | Fresh readable selected timeline; at most 20 messages (12 with `timeline`); no text or URLs |
| `relationships` | Read loaded friends, requests and restricted-account labels | Connected; at most 100; known flags distinguish unloaded lists; no fetch |
| `timeline` | Read ordinary loaded messages in the active conversation | Fresh readable timeline, at most 50 (12 with `message_details`); no deleted/ephemeral text |
| `members` | Read loaded members or DM recipients | Active channel, at most 100; no fetch |
| `presence` | Read cached status strings for that context | At most 100; no activity/private device payloads |
| `voice_state` | Read current call state and participant IDs | At most 64 participants; no raw media |
| `read_state` | Read current channel unread/mention summary | Unknown unread remains distinct from false |
| `local_settings` | Read and propose changing seven local reading preferences | Zoom/sidebar/member list/GIFs/media links/smooth scrolling/scroll speed; changes require Apply |
| `notification_settings` | Read and propose changing device-local notification preferences | Sound volume, sound toggles and unread badge; changes require Apply; no Discord notification settings |
| `navigation` | Propose channel, Home, view, profile, message or search navigation | Existing native paths; each command requires Apply |
| `local_notices` | Propose an in-app toast | At most 1,024 text bytes; requires Apply |
| `clipboard_write` | Propose replacing clipboard text | At most 4,096 bytes; requires Apply; no clipboard read |
| `voice_control` | Propose mute/deafen, leaving or watching/stopping a participant stream | Each command requires Apply and the same current call |
| `app_events` | Observe ready/navigation/context/connection/voice/settings changes | Other grants control accompanying data; no background commands |
| `message_send` | Propose sending text, replies, loaded stickers, a loaded-message forward, or opening the native attachment picker | Apply; selected accessible targets; picker discloses no file path/bytes to Wasm; preserves existing composition |
| `message_manage` | Propose editing, deleting or pinning a loaded message | Apply; native ownership/moderation checks |
| `reactions_control` | Propose adding/removing your reaction | Apply; known message and current reaction state |
| `read_state_control` | Propose channel/server read markers | Apply; existing read-state checks |
| `threads_control` | Propose creating, renaming or changing threads/forum posts | Apply; native channel/thread permissions |
| `relationship_control` | Propose friend requests, relationship changes, nicknames and user notes; open a friend DM | Apply; existing relationship and loaded-note checks |
| `account_control` | Read own status/activity preferences and propose profile, status and activity-sharing changes | Apply; profile readiness and native validation |
| `audio_settings` | Read audio preferences and propose processing, gain, local playback, device selection or a device refresh | Apply; selected IDs must remain in the host's private device lists |
| `voice_connect` | Propose joining/ringing or declining a call | Apply; connection/access checks; native call-switch confirmation |
| `camera_control` | Propose enabling/disabling your camera or selecting a host-known camera | Apply; same current call, capture availability and native permissions |
| `channel_control` | Propose channel creation/editing/deletion/reordering, channel notification settings, and DM/group controls | Apply; loaded targets and native permissions; destructive operations are identified before approval |
| `server_control` | Propose server-settings/emoji changes, creating an invite or leaving a server | Apply; loaded server/settings and native permission checks |
| `role_control` | Propose creating, editing, moving or deleting roles | Apply; native role hierarchy and permission checks |
| `moderation_control` | Propose role assignment, nicknames, kicks, prune preview/execution and member-list visibility | Apply; native hierarchy/permission checks; destructive actions are identified |
| `media_control` | Propose opening the native screen-share picker or stopping screen share | Apply; current-call checks; no source list or captured media reaches Wasm |

## ABI version 1

Existing `Invocation`, `Output`, `dispatch` and `export!` APIs and struct literal
shapes remain supported. Opt into events with `EventInvocation`, or app data and
actions with `AppInvocation` / `AppOutput`, custom activity contributions with
`RichPresenceOutput`, native recorder preferences with `VoiceMessagesOutput`,
or REST proxy configuration with `ApiProxyOutput`.
Existing compiled plugins need no rebuild.

Older hosts reject unsupported capabilities/surfaces. `api_version: 1` is not a
capability probe. Current hosts inject a public support catalog available as
`AppInvocation.host`; missing means an older host. Its string-based
`supports("message_content")` and `supports_event("typing")` helpers report host
support, never grants. Unsupported required manifest capabilities still prevent
installation before your handler runs. See [HostInfo](SDK-Inputs-and-Events#hostinfo-discover-supported-names).

Rust authors use `export!`. Other languages must export:

| Export | Contract |
| --- | --- |
| `memory` | 32-bit linear Wasm memory. No WASI or function imports. |
| `serein_alloc(i32 length) -> i32 pointer` | Allocate room for the host's UTF-8 JSON input. |
| `serein_invoke(i32 pointer, i32 length) -> i64 output` | Return UTF-8 JSON: output pointer in the high 32 bits, byte length in the low 32 bits. |

A fresh instance is destroyed after each call, including its ABI buffers.
Rust wrappers flatten into top-level JSON: there are no `invocation` or `output`
keys. Discord IDs are decimal strings, not JSON numbers. See the
[input](SDK-Inputs-and-Events#invocation-and-events) and
[output](SDK-Outputs-and-Actions#outputs-and-host-actions) field references
and [sandbox limits](API-and-Security-Reference#resource-and-privacy-limits).
Fitting a byte limit does not guarantee a handler fits the execution-fuel budget.

## Resource and privacy limits

Wasm executes on an on-demand background worker with fuel, stack and memory
limits and no WASI or host imports. Each invocation gets a new runtime; it is
dropped when the call completes. Plugin execution never happens in a render or
audio callback. The application bounds package sizes, installed plugin count,
invocation input/output, panel complexity, queues and plugin storage.

| Resource | Limit | What it means for an author |
| --- | --- | --- |
| Compiled Wasm | 4 MiB | Keep the module small; the host validates imports and compilation limits too. |
| JSON package | 16 MiB | Includes the manifest and encoded payload. |
| Linear memory | 16 MiB | Includes decoding, handler allocations and output buffers. |
| Execution fuel | 10,000,000 | Shared by parsing and execution; a valid-sized input can still exhaust it. |
| Wasm call depth / interpreter stack | 128 calls / 256 KiB | Avoid deep recursion. |
| Serialized input and output | 256 KiB each | Count UTF-8 and JSON escaping, including nested storage JSON. |
| Manifest actions / capabilities | 16 / 64 distinct | Only the 54 supported capability names are currently accepted. |
| Panel | 64 elements / 8 row levels | Includes nested children; text and input values are at most 4 KiB each. |
| Plugin storage on disk | 1 MiB | Its practical size must also fit the smaller invocation/output budget. |
| App snapshot | 64 KiB | Individual lists have smaller budgets; see the [data reference](SDK-App-Data#app-data). |
| Host proposals | 1 / 8 KiB serialized | A foreground action proposes one operation for Apply. |
| Reactive queue / rate | 32 pending calls / 64 KiB / 10 starts per second | Shared message/app events are best effort; excess work is dropped. |

Invalid output or exhausted Wasm budgets produce an execution error and can
disable the failing plugin. Snapshot collectors may instead return explicitly
partial lists, and reactive overload may drop events; handle both in your code.

Disabled plugins have no retained instance, worker, package or plugin data once
cleanup succeeds. Shared host code and bounded catalog metadata still cost some
application space. Freed allocations may remain in the process allocator; an
unchanged RSS reading alone does not mean an instance remains active.

Plugin storage is ordinary local data, not encrypted by Serein. Do not use it
for credentials. No extension diagnostics or private invocation data are
uploaded. Sandboxing and review reduce exposure but cannot prove absence of
bugs in the runtime or host; keep Serein updated.

The buffer ABI is documented in the
[authoring guide](Creating-a-Plugin#abi-version-1). The demo uses
a separate bounded temporary `serein-extension-demo` profile; it can import local
fixtures and browse the embedded starter catalog/previews but cannot download a
catalog, preview or package. `Ctrl+Shift+F12` resets a
community theme if its colors make controls difficult to read.
