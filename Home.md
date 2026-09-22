> **Preview SDK — [PR #373](https://github.com/ViceVerse-cz/Serein/pull/373), not yet released**
> Source: [Serein `886130029607`](https://github.com/ViceVerse-cz/Serein/tree/886130029607ef5ca49061ea6f71489f6d38201a).

# Serein extension SDK

Build a local Wasm plugin or declarative theme for Serein. A plugin receives a snapshot, returns native controls or proposes an action, and stops until its next invocation.

**New here?** [Build your first plugin](Creating-a-Plugin): a complete manifest, handler, build command and offline test.

## Find the field or interaction you need

| Task | Guide |
| --- | --- |
| Read an action, form value or message event | [Inputs and events](SDK-Inputs-and-Events) |
| Read channels, messages, members, voice or settings | [App data fields](SDK-App-Data) |
| Navigate, copy text or change app settings | [Outputs and host actions](SDK-Outputs-and-Actions) |
| Build a form, handle Save and remember preferences | [Panels and storage](SDK-Panels-and-Storage) |
| Pick permissions or check bounds | [Capabilities, ABI and limits](API-and-Security-Reference) |

Each reference explains the field's type, meaning, availability and how to use it.

## Build and share

- [Build your first plugin](Creating-a-Plugin)
- [Create a theme](Creating-a-Theme)
- [Test and package](Testing-and-Packaging)
- [Publish to the community catalog](Publishing-to-the-Community-Catalog)

## Examples and source

- [Rust SDK and complete example plugins](https://github.com/ViceVerse-cz/Serein/tree/886130029607ef5ca49061ea6f71489f6d38201a/examples/extensions)
- [Versioned SDK authoring guide](https://github.com/ViceVerse-cz/Serein/blob/886130029607ef5ca49061ea6f71489f6d38201a/examples/extensions/README.md)
- [Extension host contract](https://github.com/ViceVerse-cz/Serein/blob/886130029607ef5ca49061ea6f71489f6d38201a/docs/extensions.md)
- [Theme schema](https://github.com/ViceVerse-cz/Serein/blob/886130029607ef5ca49061ea6f71489f6d38201a/docs/theme-api.md)

Plugins cannot call Discord, send messages, access credentials, open files or use the network. A supporting host and explicit user grants are required for each capability.
