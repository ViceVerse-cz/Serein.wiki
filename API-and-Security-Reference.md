> **Preview SDK - [PR #373](https://github.com/ViceVerse-cz/Serein/pull/373), not yet released**
> Source: [Serein `3b4df5f96b11`](https://github.com/ViceVerse-cz/Serein/tree/3b4df5f96b1123f1d79fee8ac7ae71679491ce82).

# API and security reference

## Host contract

The `extensions` crate defines the versioned manifest, capability, action,
invocation, result and theme types. These serialized types are the compatibility
boundary; internal `client-core` structures and egui objects are not an SDK.
Unknown API versions and invalid packages are rejected before installation.

### Capability reference

Each capability is independent and requires user consent. An update requests
renewed consent; adding a read grant does not grant commands. The SDK currently
supports 20 capabilities, with at most 32 distinct declarations per manifest.

| Capability | Granted behavior | Scope / confirmation |
| --- | --- | --- |
| `selected_message` | Read selected message text | A user-invoked `message` action only |
| `composer` | Read the current draft and propose replacement | A `composer` action; replacement requires Apply |
| `storage` | Read/replace one opaque local UTF-8 value | Per-account/plugin; 1 MiB disk limit and 256 KiB invocation budget |
| `deleted_messages` | Enable host retention of already-loaded deleted messages | Activation only; bounded session memory, no deleted text sent to Wasm |
| `image_sharing` | Enable host emoji/sticker image attachment mode | Activation only; picker selection authorizes sending, Wasm receives no image bytes |
| `appearance` | Return a bounded declarative theme overlay | Native colors/control metrics; no arbitrary drawing |
| `message_events` | Observe live create/update/delete events | Active accessible conversation; bounded best-effort delivery |
| `app_context` | Read connection, current user and selected channel | Current session, optional fields |
| `channel_directory` | Read accessible cached channels | At most 100; partial directory, no fetch |
| `timeline` | Read ordinary loaded messages in the active conversation | Fresh readable timeline, at most 50; no deleted/ephemeral text |
| `members` | Read loaded members or DM recipients | Active channel, at most 100; no fetch |
| `presence` | Read cached status strings for that context | At most 100; no activity/private device payloads |
| `voice_state` | Read current call state and participant IDs | At most 64 participants; no raw media |
| `read_state` | Read current channel unread/mention summary | Unknown unread remains distinct from false |
| `local_settings` | Read and propose changing five local preferences | Zoom/sidebar/member list/GIFs/media links; changes require Apply |
| `navigation` | Propose channel, Home, view, profile, message or search navigation | Existing native paths; each command requires Apply |
| `local_notices` | Propose an in-app toast | At most 1,024 text bytes; requires Apply |
| `clipboard_write` | Propose replacing clipboard text | At most 4,096 bytes; requires Apply; no clipboard read |
| `voice_control` | Propose mute/deafen or leave for the current call | Each command requires Apply; cannot join calls or start media |
| `app_events` | Observe ready/navigation/context/connection/voice/settings changes | Other grants control accompanying data; no background commands |

### App snapshots and confirmed commands

The [app authoring guide](https://github.com/ViceVerse-cz/Serein/blob/3b4df5f96b1123f1d79fee8ac7ae71679491ce82/examples/extensions/README.md#app-snapshots-and-host-actions)
documents every field, command and bound. SDK authors use
`fn(AppInvocation) -> AppOutput` with the unchanged `export!` macro and
`dispatch_typed` for offline checks. These wrappers retain the original
`Invocation`, `EventInvocation` and `Output` APIs and flatten into ABI v1 JSON.
Unsupported capabilities/actions are rejected by older hosts; declaring v1 alone
does not make new capabilities available in an old build.

`app` contains separately granted optional `context`, `channels`, `timeline`,
`members`, `presence`, `voice`, `read_state` and `settings` groups. A missing group
is unavailable or ungranted, not an empty dataset. Snapshot construction reads
already-loaded state without network or disk IO. The complete serialized snapshot
is capped at 64 KiB. Per-group budgets are 12 KiB for channels, 24 KiB for timeline,
and 8 KiB each for members and presence, including item overhead. The timeline
skips messages larger than 4 KiB and reports partial data. Bounded list responses
expose `truncated`; voice participant IDs are capped without a completeness flag.
No snapshot includes tokens, deleted/ephemeral text, attachment bytes/URLs, raw
voice/video/screen media or the unbounded client state.
An active DM or private channel is eligible when accessible: granting timeline,
members or presence can expose that conversation's corresponding loaded data.

Foreground `message`, `composer` and `panel` actions may return one `effects`
proposal, at most 8 KiB serialized. The native result shows its exact action and
values and waits for **Apply**. Closing it does nothing. Apply rechecks the plugin,
grants, account/conversation, permissions and the specific voice call before using
the existing UI path. Navigation/search may then load ordinary service data, but
the plugin never receives a generic Discord command API. Clipboard writes never
read the clipboard; local notices are in-app toasts, not OS notifications.

Supported local preference patches are zoom 80–150%, sidebar width 190–360 logical
pixels, member-list visibility, GIF animation and hiding media links. At least
one field must be supplied; all omitted preferences remain unchanged. Voice
commands affect only the existing call; they cannot join a call or enable camera,
screen sharing or recording.

One `app_event` action may observe `ready`, `navigation`, `context`, `connection`,
`voice` and `settings`. Context events report loaded-data/freshness changes after
navigation; use `message_events` for individual message changes. Pending app
changes are coalesced per plugin and share the message-event queue/rate bounds.
The host captures a fresh, separately granted snapshot at dispatch. There are no
timers or persistent plugin instances, and delivery is best effort. App/message
events and activation cannot return host command proposals; background events
cannot open panels. Granted `storage` and `appearance` outputs remain available.

The [App Toolbox example](https://github.com/ViceVerse-cz/Serein/blob/3b4df5f96b1123f1d79fee8ac7ae71679491ce82/examples/extensions/app-toolbox/src/lib.rs) provides
a dashboard and explicit controls for all 11 command types. Its `app_event`
observer returns an empty output, and it saves no conversation data.

### Existing tools and message events

Actions are invoked by a message context-menu item, composer tool or panel
button. A plugin may also declare one `activation` action that runs in the worker
on enable/account load. With explicit `deleted_messages` consent, its boolean
`preserve_deleted_messages` output enables session-only retention of loaded deleted
messages. Deleted text is red by default. Hover and a local context menu can toggle
that highlight or remove the retained row. They never call Discord. Live service
actions stay unavailable. Default deletion, tombstone reconciliation and disk-cache
removal remain unchanged. Disabling clears
retained deleted content across active and dormant windows. Logout, lost channel
access and ordinary timeline eviction also clear it. The same 500-row / 4 MiB
per-window budget includes both live and retained deleted payloads. Input is restricted to the granted context and bounded form values.
Results can propose a composer replacement or return native headings, text, rows,
separators, buttons, text inputs, checkboxes, dropdowns and integer sliders. Standalone
panel actions are available from the composer Tools menu as well as the shop. Composer proposals require Apply, retain
the ordinary Send action and are discarded when their originating context is
stale. Account/session changes invalidate outstanding results.

The `message_events` capability allows one `message_event` action to receive
read-only create, update and delete snapshots for the active, accessible
conversation. The user must explicitly grant this access. Only accepted live
timeline events are eligible; history, search, cache loads, ephemeral messages
and other conversations are excluded. Create supplies channel/message/author IDs
and text; updates may contain partial fields; delete supplies channel and message
IDs only. Text is bounded to 16 KiB of UTF-8. The payload excludes attachments,
embeds and raw Gateway data. It can contain private conversation text when that
conversation is active, so grant access only to plugins you trust.

Event handlers run on the existing worker and may save `storage` or change
`appearance` with those separately granted capabilities. They cannot send messages,
replace the composer, open panels in the background or enable activation-only
features. Use a separate user-invoked panel to show results. The Message Counter
example stores only three saturating numeric counts, preserves malformed storage
until the user explicitly resets it, and never stores message text or identifiers.

Delivery is best effort, not exactly once or a complete audit stream. The host
requires a loaded message for updates/deletes; duplicate creates, including sends
already reconciled from a send result, may be skipped. The host
queues at most 32 pending invocations totaling 64 KiB and starts at most 10 event
invocations per second; overload drops events. Scope/account changes, lost
permissions and disabling discard pending work and reject stale results.
Reactive SDK handlers use `EventInvocation` and `dispatch_typed`; existing
`Invocation` handlers and their struct literals remain unchanged under ABI v1.
Older hosts reject the new capability/action in the manifest. They do not load
a message-event plugin merely because its manifest declares API version 1.

The **Emoji & Sticker Images** catalog plugin requests `image_sharing`. Its
activation output makes custom emoji and sticker selections stage artwork as ordinary
image attachments. Selecting artwork authorizes one send after host download and
validation, without another composer confirmation. Text drafts stay intact. Existing
file selections must be sent or removed first. Serein displays these attachments at
32px for emoji and 160px for stickers; other clients control their own attachment layout. Enabling the plugin never sends anything, grants
network access to Wasm, or changes native sticker/emoji entitlements. Disabling removes the option. Logout, account changes and channel navigation cancel
pending image preparation; already selected files follow ordinary attachment handling.
The `image_sharing` output defaults to false and is accepted only from an activation
action with that capability granted. This capability requires a supporting host.

Themes override named colors and native typography, spacing, padding and corner
radii, plus an optional embedded PNG/JPEG background with per-mode opacity and fit.
Settings > Themes > Create theme provides a native editor and portable export.
See the complete [theme API](https://github.com/ViceVerse-cz/Serein/blob/3b4df5f96b1123f1d79fee8ac7ae71679491ce82/docs/theme-api.md) for fields, bounds and inheritance.

Plugins can request the `appearance` capability to return an `appearance` object
using that same theme schema. Creators can build native appearance settings panels
with dropdowns and sliders. Activation and separately granted event actions
can also return appearance values.
An action replaces that plugin's previous appearance object; omit it to leave the
current appearance unchanged, or return `{}` to remove its overrides. A plugin can
use granted `storage` to save choices and read them during activation on the next
account load. Activation does not receive conversation text. The host overlays
plugin appearances on the selected theme in ascending plugin-ID order; the last
explicit value wins. The user's own accent color setting still takes precedence.
Disabling a plugin removes its overrides; Ctrl+Shift+F12 resets community themes
and appearance plugins.

This supports app-wide palette changes and shared native control styling, not
arbitrary code injection into egui, replacement of the app layout, custom fonts,
network access, or automatic Discord actions. Fixed-size custom-painted components
keep their existing geometry. Missing fields inherit the underlying theme.

## Resource and privacy limits

Wasm executes on an on-demand background worker with fuel, stack and memory
limits and no WASI or host imports. Each invocation gets a new runtime; it is
dropped when the call completes. Plugin execution never happens in a render or
audio callback. The application bounds package sizes, installed plugin count,
invocation input/output, panel complexity, queues and plugin storage.

Disabled plugins have no retained instance, worker, package or plugin data once
cleanup succeeds. Shared host code and bounded catalog metadata still cost some
application space. Freed allocations may remain in the process allocator; an
unchanged RSS reading alone does not mean an instance remains active.

Plugin storage is ordinary local data, not encrypted by Serein. Do not use it
for credentials. No extension diagnostics or private invocation data are
uploaded. Sandboxing and review reduce exposure but cannot prove absence of
bugs in the runtime or host; keep Serein updated.

The complete ABI and numeric limits are documented in
[`examples/extensions/README.md`](https://github.com/ViceVerse-cz/Serein/blob/3b4df5f96b1123f1d79fee8ac7ae71679491ce82/examples/extensions/README.md). The demo uses
a separate bounded temporary `serein-extension-demo` profile; it can import local
fixtures and browse the embedded starter catalog/previews but cannot download a
catalog, preview or package. `Ctrl+Shift+F12` resets a
community theme if its colors make controls difficult to read.
