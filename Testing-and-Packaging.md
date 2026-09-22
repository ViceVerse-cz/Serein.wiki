> **Preview SDK - [PR #373](https://github.com/ViceVerse-cz/Serein/pull/373), not yet released**
> Source: [Serein `3b4df5f96b11`](https://github.com/ViceVerse-cz/Serein/tree/3b4df5f96b1123f1d79fee8ac7ae71679491ce82).

# Test and package an extension

This is a complete offline example and a small Rust SDK. Copy a plugin directory and the
SDK into your own repository, edit its manifest and action, and publish the resulting
`.serein-extension` file. Any language producing compatible WebAssembly can use this ABI;
Rust authors can call `serein_extension_sdk::export!(handler)`. Keep the workspace
`Cargo.toml` and `Cargo.lock` alongside `sdk/` and the plugin directories; their
dependencies inherit from that workspace. Remove unused plugin members when copying.

Build and package from this directory (Python 3 is used only by the author):

```powershell
rustup target add wasm32-unknown-unknown
cargo build --locked --release --target wasm32-unknown-unknown
python pack.py message-delete-protector/manifest.json target/wasm32-unknown-unknown/release/message_delete_protector.wasm packages/message-delete-protector.serein-extension
python pack.py emoji-sticker-images/manifest.json target/wasm32-unknown-unknown/release/emoji_sticker_images.wasm packages/emoji-sticker-images.serein-extension
python pack.py message-counter/manifest.json target/wasm32-unknown-unknown/release/message_counter.wasm packages/message-counter.serein-extension
python pack.py app-toolbox/manifest.json target/wasm32-unknown-unknown/release/app_toolbox.wasm packages/app-toolbox.serein-extension
```

Import the package in Settings > Extensions, review the capabilities, and enable it.
Message delete protector is an example activation plugin. Its `activation` action returns
`preserve_deleted_messages: true` after the user grants `deleted_messages`. The host
keeps already-loaded messages in bounded session memory and displays deleted text in red
by default. Hover and a local context menu can toggle that highlight or remove the
retained row. They never call Discord. The host never sends message bodies to the plugin,
saves deleted bodies to disk, restores messages deleted before loading, or gives deleted
messages live service actions.
Disabling, logout, permission revocation and timeline eviction release retained content.
Emoji & Sticker Images requests `image_sharing` and returns `image_sharing: true`
from activation. While enabled, custom emoji and sticker selections stage image attachments. Wasm receives no conversation text or image bytes and cannot fetch
or send anything. Selecting artwork authorizes an immediate image send after validation; text drafts
remain intact. Disable/logout revoke the option.
Message Counter is a reactive example: it requests `message_events` and `storage`,
counts delivered create/update/delete events without storing message text or IDs,
and shows its counters only when the user opens its panel. Reset clears the counts.
App Toolbox demonstrates bounded app snapshots and user-confirmed navigation,
search, profile/message opening, clipboard writes, notices, current-call controls
and local preference changes. It requests the 13 app capabilities for demonstration;
copy only the grants and actions your own plugin needs.
Ocean, Midnight, Rose, Forest and Latte are declarative themes under `extensions/`.
The author packages compiled bytes; Serein never runs a repository's build scripts.

## Test and develop locally

Handlers remain ordinary `fn(Invocation) -> Output` functions. `Invocation`, `Output`
and `Element` implement `Clone`, `Debug`, `PartialEq`, `Eq`, `Serialize` and `Deserialize`
so tests can construct, inspect and compare actual values. For example:

```rust
use serein_extension_sdk::{dispatch, Invocation, Output, serde_json};

fn handle(input: Invocation) -> Output {
    Output { replacement: input.composer.map(|text| text.to_uppercase()), ..Default::default() }
}

#[test]
fn uppercase_draft() {
    let bytes = dispatch(br#"{"action":"upper","composer":"hello"}"#, handle).unwrap();
    let output: Output = serde_json::from_slice(&bytes).unwrap();
    assert_eq!(output.replacement.as_deref(), Some("HELLO"));
}
```

`dispatch` uses the same decoding and encoding as `export!`, without raw pointers.
It reports `InputTooLarge`, `InvalidInput`, `OutputTooLarge` or `InvalidOutput`.
Serialization stops at `MAX_IO_BYTES` (256 KiB), including escaped JSON bytes,
instead of allocating the entire oversized response first. The handler's own data
allocations still consume sandbox memory. Host checks for capability grants, action
surfaces, panel structure, theme values and execution fuel remain separate.

Use `input.value("name")` for a borrowed string and
`input.parse_value::<bool>("enabled")` / `input.parse_value::<i32>("size")` for
checkboxes and sliders. Parsing returns `Ok(None)` for an absent input and `Err`
for a malformed one; range checks remain the handler's responsibility.
`input.storage_json::<YourSettings>()` similarly distinguishes missing storage from
invalid JSON. `output.set_storage_json(&settings)` encodes into the existing opaque
storage field and preserves its previous value on failure. The final response must
still fit the I/O limit after escaping that stored JSON. These helpers do not grant
storage access or change its format; existing raw string storage remains supported.

From the repository root:

```powershell
cargo test --manifest-path examples/extensions/Cargo.toml --workspace --locked
cargo clippy --manifest-path examples/extensions/Cargo.toml --workspace --all-targets --locked -- -D warnings
cargo build --manifest-path examples/extensions/Cargo.toml --workspace --locked --release --target wasm32-unknown-unknown
cargo run --locked --release -p extensions --example sdk_check -- examples/extensions/target/wasm32-unknown-unknown/release
```

The last command tests the original packaged examples and rebuilt modules through
the real offline host sandbox, including validation, and prints module/package sizes
and invocation timings. It also exercises Message Counter's event, panel and reset
actions, including malformed stored data, plus App Toolbox's dashboard and every
host proposal type. These checks validate proposals without applying them to an
account, clipboard or call. The dedicated SDK CI job runs these checks.
Generate local API documentation with
`cargo doc --manifest-path examples/extensions/Cargo.toml --locked -p serein-extension-sdk --no-deps`.

## Install and remove

Themes and plugins are published together in
[Serein-extensions](https://github.com/ViceVerse-cz/Serein-extensions).
Opening Settings > Themes or Extensions checks that repository's shared catalog
on the existing worker. Normal builds embed no package payloads; bundled examples
remain available only in offline demo/test builds.
The last valid catalog and installed packages remain available offline. Refresh
retries immediately. Catalog changes add/remove available choices and mark
installed updates; they never install, update or delete packages automatically.
A refresh shows a spinner without disabling local controls; choosing a local action
cancels a pending catalog/thumbnail request.
Updating an inactive theme preserves the current selection. Locally created or
imported packages are never replaced by catalog updates.

Enable downloads the selected, hash-pinned package after its capabilities have
been accepted. Updates are manual and require renewed capability consent.
Import selects a local `.serein-extension` JSON package. An import is unreviewed;
importing alone does not grant it capabilities or execute it.

Disable stops accepting results immediately, then removes Serein's downloaded
package, temporary files and extension data. A failure to remove files is shown
and cleanup is retried on the next load. Re-enabling requires downloading or
importing the package again and starts with fresh extension settings. Serein
never deletes the creator's Git repository, the user's imported original, or an
exported theme/image source.

Plugin grants and data belong to the signed-in account. Logout invalidates
plugin results, drains bounded in-flight work and clears that account's extension data. Theme selection is a device
preference. There is no periodic background polling or automatic package update.
