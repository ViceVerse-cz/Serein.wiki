> **Preview SDK - [PR #373](https://github.com/ViceVerse-cz/Serein/pull/373), not yet released**
> Source: [Serein `3b4df5f96b11`](https://github.com/ViceVerse-cz/Serein/tree/3b4df5f96b1123f1d79fee8ac7ae71679491ce82).

# Serein extension SDK

Build local, opt-in Wasm plugins and declarative themes for the native client. Start with an offline example and request only the capabilities your plugin needs.

## Creator guides

- [Create a plugin](Creating-a-Plugin)
- [Create a theme](Creating-a-Theme)
- [Test and package](Testing-and-Packaging)
- [Publish to the community catalog](Publishing-to-the-Community-Catalog)
- [API and security reference](API-and-Security-Reference)
- [Capability reference](API-and-Security-Reference#capability-reference)

## Examples and source

- [Rust SDK and complete example plugins](https://github.com/ViceVerse-cz/Serein/tree/3b4df5f96b1123f1d79fee8ac7ae71679491ce82/examples/extensions)
- [Versioned SDK authoring guide](https://github.com/ViceVerse-cz/Serein/blob/3b4df5f96b1123f1d79fee8ac7ae71679491ce82/examples/extensions/README.md)
- [Extension host contract](https://github.com/ViceVerse-cz/Serein/blob/3b4df5f96b1123f1d79fee8ac7ae71679491ce82/docs/extensions.md)
- [Theme schema](https://github.com/ViceVerse-cz/Serein/blob/3b4df5f96b1123f1d79fee8ac7ae71679491ce82/docs/theme-api.md)

Plugins cannot call Discord, send messages, access credentials, open files or use the network. A supporting host and explicit user grants are required for each capability.
