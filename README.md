# ACE Music for Kimi Code

[简体中文](readme/README_zh_Hans.md)

Create ACE Music songs and lyrics, upload reference audio, cover one owned track, blend two, and retrieve the original task. This Kimi Code integration connects to the [hosted ACE Music MCP](https://platform.acedata.cloud/documents/mcp-acemusic). You can use the plugin independently of other music integrations.

## Install

In Kimi Code 2.2.0 or newer, run this slash command.

```text
/plugins install https://github.com/AceDataCloud/ACEMusicKimiCode
```

Set `ACEDATACLOUD_API_TOKEN` in the environment of the Kimi process using your secret manager. Restart Kimi, reload the plugin and check `/mcp`. Get a general or service API key with ACE Music access from [Applications](https://platform.acedata.cloud/console/applications). Enter the raw key through the client configuration. Keep it out of prompts and repositories.

## First use

Ask “List the ACE Music models and capabilities.” This only reads service information. To make a song, describe the idea or provide the title, lyrics and style. A successful song task returns two candidates. Uploading a reference and generating lyrics are separate billable actions. For a cover, supply one owned audio ID; for a mashup, two different compatible IDs. Keep the returned task ID and query it after reconnecting. [Pricing](https://platform.acedata.cloud/services/acemusic) · [MCP tool reference](https://platform.acedata.cloud/documents/mcp-acemusic)

## Release archive

The Check plugin workflow packages the checked-out commit after its tests pass. Download `ace-music-kimi-plugin` from the workflow run for the reviewed main commit. It contains `ACEMusicKimiCode-<version>.zip` and its `.zip.sha256` file. Validate the pair with `sha256sum -c ACEMusicKimiCode-<version>.zip.sha256` before attaching both files to a matching `v<version>` release.
