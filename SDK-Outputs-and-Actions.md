> **Preview SDK - [PR #373](https://github.com/ViceVerse-cz/Serein/pull/373), not yet released**
> Source: [Serein `a248c79b7e6c`](https://github.com/ViceVerse-cz/Serein/tree/a248c79b7e6c337d0ea630d43057df77fc50c074).

# Outputs and host actions

A handler returns a result describing what Serein should display or do. Some
fields update the plugin's local state immediately; a draft change or app action
is a proposal that the user must approve. Capability consent and **Apply** are
separate steps.

This reference describes the SDK in this source revision. App capabilities need
a supporting host; older hosts reject an unsupported manifest even when its
`api_version` is `1`. The original `Invocation` and `Output` remain supported.

### Choose the Rust result type

Use `Output` for panels, draft proposals, storage and appearance. Use `AppOutput`
when returning a `HostEffect`. Its `output` field contains the original `Output`,
and its `effects` field contains the app proposal. For an `AppInvocation`, panel
values and saved storage are under `input.invocation`.

This complete handler proposes opening General settings. Declare a `panel`
action named `open-settings` and the `navigation` capability in its manifest.

```rust
use serein_extension_sdk::{AppInvocation, AppOutput, AppView, HostEffect};

fn handle(input: AppInvocation) -> AppOutput {
    if input.app_event.is_some() || input.message_event.is_some() {
        return AppOutput::default();
    }
    match input.invocation.action.as_str() {
        "open-settings" => AppOutput {
            effects: vec![HostEffect::OpenView { view: AppView::Settings }],
            ..Default::default()
        },
        _ => AppOutput::default(),
    }
}

serein_extension_sdk::export!(handle);
```

The Rust wrappers do **not** add JSON nesting. The SDK serializes that result as
one flat object:

```json
{
  "replacement": null,
  "panel": [],
  "storage": null,
  "effects": [{"type": "open_view", "view": "settings"}]
}
```

There is no `"output"` property on the wire. Likewise, input fields such as
`action` and `values` are top-level JSON properties, not an `"invocation"` object.
The complete serialized response must fit 256 KiB, including JSON escaping.
The host rejects unknown output fields and invalid field types.

### Every output field

The Rust paths below are relative to `AppOutput`. When using the original
`Output` directly, omit the `output.` prefix.

| JSON field / Rust field | Value and required capability | When it takes effect |
| --- | --- | --- |
| `replacement` / `output.replacement` | Optional string; `composer`. The invocation must actually contain composer text. | **Apply to Draft** replaces the original, still-unchanged draft. It never sends a message. |
| `panel` / `output.panel` | Array of native `Element` values; no separate panel capability. | A foreground result displays it. Message/app event handlers must return no elements. Activation does not display returned panels. |
| `storage` / `output.storage` | Optional opaque UTF-8 string; `storage`. | A valid foreground or event result replaces the plugin's saved value before result approval. Activation can read storage but this build does not persist its returned storage. |
| `appearance` / `output.appearance` | Optional `Theme` object; `appearance`. | An accepted result updates the plugin's appearance overlay immediately, including activation and event results. No Apply button is involved. |
| `preserve_deleted_messages` / `output.preserve_deleted_messages` | Boolean, default `false`; `deleted_messages` is required for `true`. | Only an `activation` action may enable host retention of already-loaded deleted messages. |
| `image_sharing` / `output.image_sharing` | Boolean, default `false`; `image_sharing` is required for `true`. | Only an `activation` action may enable the host's emoji/sticker image attachment mode. Enabling it does not send anything. |
| `effects` / `effects` | Array containing at most one `HostEffect`; its capability is checked separately. | The native result describes the action. It runs only after its **Apply** button is clicked and current access is rechecked. |

Closing a result discards its pending app/draft proposal. It does not undo
storage or appearance updates already accepted from that invocation. A panel's
own button runs another handler; it is different from the host's Apply button.

### Missing, null and empty values

| Field | Omitted or `null` | Explicit empty value |
| --- | --- | --- |
| `replacement` | No draft proposal. | `""` proposes clearing the draft; Apply is still required. |
| `storage` | Leave the saved value unchanged. | `""` saves an empty string. It does not remove the value and is not valid JSON for `storage_json`. |
| `appearance` | Leave this plugin's current overlay unchanged. | `{}` removes this plugin's overrides, exposing the underlying theme and other overlays. |
| `panel` | Omitted means `[]`; `null` is invalid. | `[]` supplies no panel elements; it is not a command to close a foreground result. |
| `effects` | Omitted means `[]`; `null` is invalid. | `[]` makes no app proposal. |
| Activation booleans | Omitted means `false`; `null` is invalid. | `false` does not enable the feature in an activation result. These are not runtime toggle commands for other surfaces. |

Every returned appearance object replaces the previous object from that plugin;
it is not a patch to the plugin's old overlay. Omitted theme fields inherit from
the underlying appearance. To save choices across account loads, store them in
a normal action and restore the overlay from activation's storage input. See the
[theme API](Creating-a-Theme) for palette and style fields.

A complete immediate appearance result with the `appearance` grant is:

```json
{"appearance":{"dark":{"colors":{"accent":"#55CBD7"}}}}
```

Draft proposals must also satisfy the client's ordinary draft rules at Apply:
at most 2,000 characters and the account's bounded draft budget. If the account,
conversation or original draft changed, rerun the composer action. A subsequent
panel-button invocation does not receive the previous composer text and cannot
return a replacement just because its manifest also requests `composer`.

### Rules for every host action

Only foreground `message`, `composer` and `panel` actions may return `effects`.
An `activation`, `message_event` or `app_event` action cannot return them. Return
at most one proposal, at most 8 KiB for the serialized `effects` array, and do not
combine a proposal with a non-null `replacement` in the same result.

The user sees the actual operation and values before applying it. Apply rechecks
that the plugin is enabled, its capability is still granted, the account and
originating conversation are unchanged, and that conversation is accessible.
Each operation also has its own checks below. A stale proposal fails instead of
following a later navigation or controlling a replacement call.

All examples below are complete JSON output objects. Other output fields are
optional. IDs such as `"20"` are illustrative: use real IDs from granted input.
Channel, message and user IDs are strings of decimal digits representing nonzero
`u64` values, at most 20 bytes, not JSON numbers or names.

### Open conversations, profiles and search

These six action types require `navigation`. Read capabilities remain separate:
request `channel_directory`, `app_context` or another read grant only when your
handler needs the corresponding input data.

| JSON `type` / Rust variant | Required fields | What Apply does |
| --- | --- | --- |
| `navigate` / `Navigate` | `channel_id`: string ID. | Opens a channel already known and readable in this session, using normal navigation. |
| `home` / `Home` | None. | Opens Friends/Home and clears the current conversation selection. |
| `open_view` / `OpenView` | `view`: one `AppView` string from the table below. | Opens the named native view. |
| `open_profile` / `OpenProfile` | `user_id`: string ID. | Opens your profile, a known friend's profile, or a user known in the readable current conversation. Arbitrary unknown users are rejected. |
| `jump_to_message` / `JumpToMessage` | `channel_id` and `message_id`: string IDs. | Uses normal message navigation in a known readable text channel. Requires a connected session; a known-deleted target is unavailable. |
| `search` / `Search` | `query`: nonblank search string, at most 256 UTF-8 bytes, without control characters. | Runs the normal search in the current readable conversation when connected. Normal search syntax validation also applies. |

Open a known channel:

```json
{"effects":[{"type":"navigate","channel_id":"20"}]}
```

Return Home:

```json
{"effects":[{"type":"home"}]}
```

Open Appearance settings:

```json
{"effects":[{"type":"open_view","view":"appearance"}]}
```

Open a known user's profile:

```json
{"effects":[{"type":"open_profile","user_id":"300"}]}
```

Jump to a message:

```json
{"effects":[{"type":"jump_to_message","channel_id":"20","message_id":"200"}]}
```

Search the active conversation:

```json
{"effects":[{"type":"search","query":"release notes"}]}
```

Navigation, profile and search views may load ordinary service data after Apply.
They do not give Wasm a network API or a search-results callback. Channel/Home
navigation also respects the native guard for unfinished server-settings edits.

### All 18 AppView values

Every row uses `open_view` and requires `navigation` plus a valid proposal context.
The thirteen settings destinations simply open a page; they do not change its
settings. Other views have the extra conditions described here.

| JSON value / Rust variant | Native destination | Use conditions or effect |
| --- | --- | --- |
| `friends` / `Friends` | Friends / Home | Same behavior as `home`. |
| `search` / `Search` | Conversation search | A readable active text conversation and connected session; opens the search controls, preserving an existing query for that conversation. |
| `pins` / `Pins` | Pinned messages | A readable active text conversation and connected session; requests its pins. |
| `members` / `Members` | People / member list | A readable active text conversation; opens the list, enables its wide-window visibility preference and uses normal member loading when available. |
| `threads` / `Threads` | Threads / archived posts | An accessible selected guild text, announcement, forum or media parent channel; requires connection and history access. It cannot browse an arbitrary unselected parent. |
| `settings` / `Settings` | General | Opens General settings. |
| `account` / `Account` | My Account | Opens the current account's page. |
| `profile_settings` / `ProfileSettings` | Profile | Opens your profile editor; does not submit edits. |
| `appearance` / `Appearance` | Appearance | Opens appearance and reading controls. |
| `messaging_permissions` / `MessagingPermissions` | Messaging Permissions | Opens messaging privacy controls. |
| `notifications` / `Notifications` | Notifications | Opens notification preferences. |
| `activity` / `Activity` | Game Activity | Opens activity settings. |
| `voice_settings` / `VoiceSettings` | Voice & Video | Opens device and voice settings; does not join a call or start media. |
| `keybinds` / `Keybinds` | Keybinds | Opens keyboard shortcuts. |
| `storage` / `Storage` | Data & Privacy | Opens local storage controls; does not clear data. |
| `updates` / `Updates` | Updates | Opens update settings; does not install an update. |
| `extensions` / `Extensions` | Extensions | Opens the plugin shop and installed plugins. |
| `themes` / `Themes` | Themes | Opens the theme shop and installed themes. |

`profile_settings` edits your own profile. `open_profile` instead opens a known
user's profile card. The view named `storage` opens app settings; it is unrelated
to the plugin `storage` output field.

### Show a local notice or copy text

| JSON `type` / Rust variant | Required fields | Capability and behavior |
| --- | --- | --- |
| `notice` / `Notice` | `text`: nonblank string, at most 1,024 UTF-8 bytes. | `local_notices`; shows an in-app toast prefixed by the plugin name after Apply. It is not an operating-system notification. |
| `copy_text` / `CopyText` | `text`: string, at most 4,096 UTF-8 bytes; empty is allowed. | `clipboard_write`; replaces clipboard text after Apply. It never reads the clipboard. |

```json
{"effects":[{"type":"notice","text":"Your local review is ready."}]}
```

```json
{"effects":[{"type":"copy_text","text":"Synthetic meeting notes\nReview the release checklist."}]}
```

These are alternatives: two effects in one output are invalid. Ask the user to
run a separate action for each operation.

### Control the current call

Both action types require `voice_control`. The optional `voice_state` read grant
lets a handler inspect the call first, but does not authorize changing it.

| JSON `type` / Rust variant | Required fields | What Apply does |
| --- | --- | --- |
| `set_voice` / `SetVoice` | `muted`: boolean; `deafened`: boolean. Both must be supplied. | Sets the current call's local mute and deafen choices through the ordinary call controls. |
| `leave_voice` / `LeaveVoice` | None. | Leaves the same call that was active when this invocation was created. |

Mute without deafening:

```json
{"effects":[{"type":"set_voice","muted":true,"deafened":false}]}
```

Leave that call:

```json
{"effects":[{"type":"leave_voice"}]}
```

`muted: true` stops microphone transmission. `deafened: true` deafens the call and
also mutes transmission, even if `muted` is `false`. `muted` remains the separate
self-mute choice: to undeafen while staying muted, send `true, false`; to request
both off, send `false, false`. These are explicit values, not toggles. Normal
call availability and speaking permissions still apply; the host can retain a
required mute and rejects an unavailable unmute.

The host records both the call channel and its local request identity **before**
running the plugin. If the call ends, switches channels, or is replaced by a new
call on the same channel, Apply rejects the old proposal. The plugin cannot
choose or forge that identity. There must already be a call: neither action can
join a channel, start a call, enable a camera, share a screen or record media.

### Change local reading settings

`set_local_settings` / `HostEffect::SetLocalSettings` requires `local_settings`.
Its required `settings` object is a `LocalSettingsPatch`: include only the fields
you want to change. Apply reads the other preferences at that moment and preserves
them.

| Optional field | Type and allowed values | Meaning |
| --- | --- | --- |
| `zoom_percent` | Integer, 80 through 150 inclusive. | App zoom percentage. |
| `sidebar_width` | Integer, 190 through 360 inclusive. | Channel/conversation sidebar width in logical pixels, before display scaling. |
| `show_members` | Boolean. | Keep the People/member list open in wide windows. |
| `animate_gifs` | Boolean. | Allow visible chat GIFs to animate automatically. |
| `hide_media_links` | Boolean. | Hide standalone image/GIF links when their preview is shown. |

```json
{
  "effects": [{
    "type": "set_local_settings",
    "settings": {"zoom_percent": 110, "animate_gifs": false}
  }]
}
```

An omitted or `null` patch field means unchanged. At least one field must contain
a value: `{}` or an all-null patch is invalid. `false` is a real boolean change,
not an omitted value. A value equal to the current preference is allowed.
Unknown fields and out-of-range values are rejected. Other preferences, including
external-link confirmation, are outside this patch.
