# Publish to the community catalog

Serein's free catalog lists reviewed package bytes. The creator owns the source repository and release; Serein records where those exact bytes came from.

## 1. Prepare the source repository

Before submission, the repository must contain:

- Source for the submitted version
- A license compatible with the code and assets you publish
- Reproducible build and packaging instructions
- The manifest used inside the package
- No credentials, private Discord data, or generated secrets

Commit the final source and record its full commit ID:

```sh
git rev-parse HEAD
```

The catalog accepts a 40- or 64-character hexadecimal source commit.

## 2. Publish a versioned release

Create a version tag such as `v1.0.0` and attach the final `.serein-extension` file to a public GitHub Release. Use a versioned HTTPS URL and never replace a published artifact. If any byte changes, publish a new version and tag.

The manifest version, source commit, artifact, hash, and byte count must all describe the same release.

## 3. Add an optional preview

A catalog entry may include one original or properly licensed PNG/JPEG showing the listed version.

- Prefer a 16:9 image.
- Pin the URL to a release or source commit.
- Record its own SHA-256 and exact byte count.
- Keep the compressed file at or below 256 KiB and each edge at or below 4,096 pixels.
- Do not include private accounts, messages, notifications, or credentials.

Packages without an image remain valid and receive a built-in illustration or palette preview.

## 4. Add the catalog entry

Fork [`ViceVerse-cz/Serein`](https://github.com/ViceVerse-cz/Serein), edit [`extensions/catalog.json`](https://github.com/ViceVerse-cz/Serein/blob/main/extensions/catalog.json), and add one entry:

```json
{
  "manifest": {
    "api_version": 1,
    "id": "hello-serein",
    "name": "Hello Serein",
    "version": "1.0.0",
    "author": "Your name",
    "license": "MIT",
    "source": "https://github.com/your-name/hello-serein",
    "kind": "plugin",
    "capabilities": [],
    "actions": [
      {"id": "open", "label": "Open hello panel", "surface": "panel"}
    ]
  },
  "release_url": "https://github.com/your-name/hello-serein/releases/download/v1.0.0/hello-serein.serein-extension",
  "sha256": "64-lowercase-hexadecimal-digits",
  "download_bytes": 12345,
  "source_commit": "full-source-commit",
  "description": "A short explanation of what the plugin does."
}
```

The catalog manifest must match the manifest inside the package. `release_url` must use HTTPS. Descriptions may contain at most 256 characters and 1,024 UTF-8 bytes, without control characters.

To include a preview, add:

```json
{
  "preview": {
    "url": "https://github.com/your-name/hello-serein/releases/download/v1.0.0/preview.png",
    "sha256": "64-lowercase-hexadecimal-digits",
    "download_bytes": 54321
  }
}
```

## 5. Open the pull request

Use a title such as `feat(extensions): list hello-serein 1.0.0`. In the description include:

- Source repository and exact source commit
- Build and packaging commands
- Release artifact URL, SHA-256, and exact byte count
- Requested capabilities and why each is needed
- License and asset provenance
- Offline import/test results and supported Serein version
- Preview provenance when supplied

Maintainers review the source-to-artifact relationship, manifest, capabilities, license, bounds, and behavior. A catalog checksum identifies reviewed bytes; it is not a signature or a guarantee that code has no bugs.

The entry becomes available only after the catalog pull request merges. Every update needs a new version, artifact, source commit, hash, review, and explicit user update consent.
