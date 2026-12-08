# mrogcraft

A Minecraft Java Edition **1.21.1** resource pack (`pack_format` 34), based on *Stay True* by HaiMcFly, with:

- 50 custom paintings (every vanilla variant, 128 px per block)
- Custom flower textures and Twilight Forest sounds

## Download

Get the zip from the [latest release](../../releases/latest).

## Use it as a server resource pack

In `server.properties`, set `resource-pack` to the release zip's direct download URL and `resource-pack-sha1` to its SHA-1. Both values are listed in each release's notes. For example:

```properties
resource-pack=https://github.com/thomasgorman7/mrogcraft/releases/download/v1/mrogcraft-v1.zip
resource-pack-sha1=<sha1 from the release notes>
require-resource-pack=false
```

The SHA-1 changes with every release, so update both lines whenever you switch to a new version.
