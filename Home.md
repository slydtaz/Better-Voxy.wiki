# Better Voxy Wiki — All Pages

This is a combined review/copy document. For a native GitHub Wiki, upload each page as its own Markdown file. Keep `_Sidebar.md` and `_Footer.md` at the Wiki repository root.

---

<!-- FILE: Chunksmith-Guide.md -->

# Chunksmith Guide

Chunksmith is the chunk pre-generation tool selected for Better Voxy instead of the regular Chunky mod. It can pre-generate world chunks and build distant-horizon LOD data for supported renderers such as Voxy as it goes.

**Official documentation:** [Chunksmith Commands](https://github.com/Kishku7/Chunksmith/wiki/Commands) · [Chunksmith Settings](https://github.com/Kishku7/Chunksmith/wiki/Server-settings) · [Chunksmith on Modrinth](https://modrinth.com/plugin/chunksmith)

The commands below reflect the Chunksmith 4.x command structure. Commands and supported settings can change between versions; check the documentation matching the version installed in Better Voxy.

## Understand the two command roots

- `/cs` controls server-side chunk pre-generation, server settings, and the server's LOD store. On a dedicated server, you need operator permissions or must use the server console.
- `/csclient` controls your own client-side LOD state and settings. It does not require operator permissions.
- In single-player, Minecraft runs an integrated server, so both command roots may be available for their separate purposes.
- When playing on someone else's server, you normally cannot start server-side pre-generation; use `/csclient` commands for your own client state.

## Basic pre-generation example

Back up the world first. Then use a modest radius for the first test. This example selects the Overworld, centers the selection on world spawn, selects a circle and starts the task:

```text
/cs world minecraft:overworld
/cs spawn
/cs radius 1000
/cs shape circle
/cs pattern concentric
/cs start
```

A radius of `1000` is only an example for a smaller initial test, not a recommended setting for every computer or world. Larger areas require more time, CPU work, and disk space. Increase the radius only after verifying that the task is behaving as expected.

## Monitor and control the task

```text
/cs progress
/cs status
/cs pause
/cs continue
```

- `/cs progress` reports generation progress and rate.
- `/cs status` reports task status and additional LOD backchannel state.
- `/cs pause` pauses the task.
- `/cs continue` resumes a paused task.

Use `/cs help` to inspect the command help available in the installed version. Avoid commands that cancel or discard a task unless you understand their effect.

## Voxy LOD client commands

If distant terrain is not appearing, start with:

```text
/csclient status
```

This reports information about the local client store and detected renderers. For applicable versions, `/csclient inject_voxy` replays stored LOD data into Voxy, which can be useful if Voxy was installed after pre-generation or if its data needs to be re-injected. Read the current [official command documentation](https://github.com/Kishku7/Chunksmith/wiki/Commands) before using reset or injection commands, because they can affect client-side LOD caches.

## Change configuration settings

Chunksmith exposes server settings through `/cs set <name> <value>` and client LOD settings through `/csclient set <name> <value>`. Use exact setting names and accepted values from the version-specific documentation.

The server configuration file is commonly located at:

```text
config/chunksmith/config.json
```

To edit it safely:

1. Close Minecraft or stop the server before editing the file by hand.
2. Make a backup copy of `config/chunksmith/config.json`.
3. Change one setting at a time and keep the value in the format expected by the file.
4. Restart or use the documented reload command, as appropriate for that setting.
5. Test the result before making more changes.

For example, the Chunksmith 4.3.0+26.2 release documents `worldEnterPregenCenter` with values such as `origin`, `spawn`, or an explicit coordinate pair. The command form for coordinates requires quotes, for example `/cs set worldEnterPregenCenter "512,-64"`. Check the [release notes for your exact version](https://modrinth.com/plugin/chunksmith/version/4.3.0%2B26.2) before copying this example.

## Common LOD troubleshooting

- Make sure the renderer (Voxy) is installed on the client, not unnecessarily on the dedicated server.
- Check the Chunksmith version on both sides in multiplayer; client and server must use compatible major versions for LOD transport.
- Compare server-side `/cs lod status` with client-side `/csclient status` when diagnosing LOD delivery in multiplayer.
- If a task is too heavy, pause it and reduce the selection size.
- Include the relevant version numbers, settings, and a sanitized log excerpt when asking for help.

---

<!-- FILE: Configuration.md -->

# Configuration

Better Voxy combines Voxy with optimization mods. The exact settings and filenames depend on the version of each included mod.

## Open the instance folder

1. Open the Modrinth App.
2. Select your Better Voxy instance.
3. Open the instance menu and choose the option to open its folder.
4. Look for the `config` directory.

Some mods expose settings through Mod Menu or an in-game configuration screen. If a mod does not have an in-game editor, use that mod's official documentation before manually changing a file.

## Safe editing procedure

1. Close Minecraft before manually editing configuration files.
2. Make a backup of the file you intend to change.
3. Change one setting at a time.
4. Start the game and test the result.
5. If the game becomes unstable or the result is worse, close the game and restore the backup.

Use the exact filename, key, and value format required by your installed mod version. Do not create a guessed configuration file or copy settings from a different Minecraft version without checking compatibility.

## Voxy and render-distance settings

Change render-distance and LOD-related values gradually. Higher values can increase memory usage, storage needs, or GPU workload. If you use shaders, temporarily disable them while troubleshooting visual glitches so you can check whether the shader setup is involved.

## Chunksmith settings

Chunksmith's server configuration is commonly located at `config/chunksmith/config.json`. Server-side settings can also be changed with `/cs set <name> <value>`, while client LOD settings use `/csclient set <name> <value>` in applicable versions.

Use the official documentation for accepted setting names and values: [Commands](https://github.com/Kishku7/Chunksmith/wiki/Commands) and [Server settings](https://github.com/Kishku7/Chunksmith/wiki/Server-settings).

## Report a configuration issue

Include:

- The file or setting you changed.
- The original and new value, if known.
- Whether the issue persists after restoring the original value.
- Whether the same issue occurs in a clean Better Voxy instance.

Never post passwords, access tokens, private server addresses, or other sensitive information in a public issue.

---

<!-- FILE: Contributing.md -->

# Contributing to Better Voxy

Thank you for helping improve Better Voxy.

## Choose the right form

- **Mod suggestions:** include the official project link, explain what the mod adds, and mention known compatibility concerns.
- **Configuration suggestions:** describe the current behavior, proposed change, and possible trade-offs.
- **Minor or unknown bugs:** use this for issues that do not crash the game.
- **Crashes or serious issues:** use this for launch failures, crashes, severe freezes, suspected mod conflicts, or configuration-related failures.

Use the [GitHub issue form chooser](https://github.com/slydtaz/Better-Voxy/issues/new/choose).

## Helpful bug reports

Please include, when relevant:

- Better Voxy, Minecraft, and Fabric Loader versions.
- Steps to reproduce the problem.
- Whether the problem occurs in an unchanged, clean installation.
- Which mods were added, removed, or updated.
- Which configuration files were edited and what changed.
- A crash report or a relevant section/link from `logs/latest.log`.

If you do not know which mod caused the issue, say so. Do not guess.

## Protect private information

Before sharing logs, remove access tokens, personal data, and private server addresses. Never upload an entire Minecraft directory, world save, or mod JAR as an issue attachment.

## Suggestions and contributions

Search existing issues before opening a duplicate. Keep one main problem per issue, use clear titles, and be respectful. Suggestions are evaluated for compatibility, stability, performance, maintenance, scope, licensing, and distribution permissions. A suggestion does not guarantee inclusion.

---

<!-- FILE: Credits-and-AI-Assistance.md -->

# Credits and AI Assistance

This documentation was drafted, translated, and organized with assistance from ChatGPT, an AI assistant. The project maintainer chooses what to publish and is responsible for reviewing the final content, confirming that technical instructions match the included mod versions, and correcting errors when found.

AI assistance was used for writing, translation, organization, preparing help templates, and generating proposed project artwork. The exact contribution varies by asset and should be disclosed accurately wherever the platform requests it. This does not mean that the third-party mods included or referenced by Better Voxy were created by AI, and it does not change their authorship, licenses, or distribution terms.

Mod commands, configuration names, compatibility details, and platform policies can change. Consult the relevant upstream project documentation for version-specific information and report corrections through the [GitHub issue tracker](https://github.com/slydtaz/Better-Voxy/issues).

---

<!-- FILE: Home.md -->

# Better Voxy Wiki

Welcome to the documentation for **Better Voxy**, a Minecraft Java modpack focused on Voxy distant-terrain rendering and a selection of optimization mods.

- **Minecraft version:** 26.2
- **Mod loader:** Fabric
- **Source repository:** https://github.com/slydtaz/Better-Voxy

## Guides

- [Installation](Installation)
- [Chunksmith Guide](Chunksmith-Guide)
- [Configuration](Configuration)
- [Troubleshooting](Troubleshooting)
- [Support and Bug Reports](Support)
- [Mod and Configuration Suggestions](Mod-and-Configuration-Suggestions)
- [Contributing](Contributing)
- [Release Checklist](Release-Checklist)
- [Project Links](Project-Links)
- [Credits and AI Assistance](Credits-and-AI-Assistance)

## Get help

- [Choose a GitHub issue form](https://github.com/slydtaz/Better-Voxy/issues/new/choose)
- [Browse existing issues](https://github.com/slydtaz/Better-Voxy/issues)
- [Source repository](https://github.com/slydtaz/Better-Voxy)

When reporting a problem, include the Better Voxy version, Minecraft version, Fabric Loader version, steps to reproduce, and relevant logs. Remove access tokens, private server addresses, and personal information before sharing logs.

## Important notes

- Back up important worlds before running chunk pre-generation or changing important settings.
- Test major configuration changes in a separate instance or world whenever possible.
- Chunksmith is the pre-generation tool used by this pack instead of the regular Chunky mod.
- Third-party mods and assets remain subject to their own licenses and distribution permissions.

---

<!-- FILE: Installation.md -->

# Installation

## Install through the Modrinth App

1. Open the Better Voxy project page on Modrinth.
2. Download the `.mrpack` file for the version you want to use.
3. Open the Modrinth App.
4. Choose the option to import a modpack from a file.
5. Select the downloaded Better Voxy `.mrpack`.
6. Wait for the app to download the files listed by the pack and create the instance.
7. Launch the new instance.

Use the Minecraft and Fabric Loader versions shown on the version page. The first launch can take longer while Minecraft initializes its resources and mods.

## Recommended precautions

- Back up important worlds before testing the pack or pre-generating chunks.
- Start with an unmodified instance before adding extra mods, shaders, or resource packs.
- Make a separate copy of the instance before experimenting with additional mods or configuration changes.
- Do not copy the entire client modpack into a dedicated server. Check each mod's environment requirements and the server's instructions.

## Dependencies

The Modrinth App should automatically download files declared by the modpack. If the launcher reports a missing dependency, do not download a random JAR from an unofficial site; check the version page and the official project page for that dependency.

## If import fails

1. Download the `.mrpack` again in case the file was incomplete.
2. Confirm the file extension is `.mrpack`, not `.zip`.
3. Let the Modrinth App finish updating and installing files, then try again.
4. If the error persists, use the [crash or serious issue form](https://github.com/slydtaz/Better-Voxy/issues/new?template=04-crash-or-serious-issue.yml) and include the error message. Remove tokens and private account details from logs.

---

<!-- FILE: Mod-and-Configuration-Suggestions.md -->

# Mod and Configuration Suggestions

Suggestions are welcome when they fit Better Voxy's focus on Voxy, distant-terrain rendering, and client optimization.

## Suggest an additional mod

Use the [mod suggestion form](https://github.com/slydtaz/Better-Voxy/issues/new?template=01-add-mod.yml). Include:

- The exact mod name and official project link.
- Compatibility with the Minecraft and Fabric versions used by Better Voxy.
- What problem the mod solves or what benefit it adds.
- Known conflicts, performance trade-offs, and required dependencies, if known.
- Whether you believe it should be required, optional, or simply evaluated.

Do not attach mod JARs. Link to the official project page instead.

## Suggest a configuration change

Use the [configuration suggestion form](https://github.com/slydtaz/Better-Voxy/issues/new?template=02-settings-change.yml). Explain the current behavior, proposed change, use case, and potential performance or compatibility trade-offs. If you know the relevant config file and setting name, include them; otherwise, describe the setting in plain language.

## How suggestions are evaluated

Suggestions may be assessed based on compatibility, stability, performance, usability, maintenance effort, licensing, and permission to redistribute the relevant files through Modrinth. More mods do not automatically make a better pack.

A suggestion may be declined if it duplicates existing functionality, introduces conflicts, significantly increases resource use, is unmaintained, or cannot legally be redistributed.

---

<!-- FILE: Project-Links.md -->

# Project Links

Use these links when configuring the Better Voxy project page on Modrinth.

- **Source:** https://github.com/slydtaz/Better-Voxy
- **Issue tracker:** https://github.com/slydtaz/Better-Voxy/issues
- **Native GitHub Wiki:** https://github.com/slydtaz/Better-Voxy/wiki
- **Documentation files in the main repository:** https://github.com/slydtaz/Better-Voxy/tree/main/docs/wiki

## Direct issue forms

- [Suggest a mod](https://github.com/slydtaz/Better-Voxy/issues/new?template=01-add-mod.yml)
- [Suggest a configuration change](https://github.com/slydtaz/Better-Voxy/issues/new?template=02-settings-change.yml)
- [Minor or unknown bug](https://github.com/slydtaz/Better-Voxy/issues/new?template=03-bug-minor-or-unknown.yml)
- [Crash or serious issue](https://github.com/slydtaz/Better-Voxy/issues/new?template=04-crash-or-serious-issue.yml)

Use the native Wiki URL once the pages are published there. The same documentation can also be maintained in the main repository if you want a backup outside the Wiki.

---

<!-- FILE: Release-Checklist.md -->

# Release Checklist

Use this checklist before publishing a new Better Voxy version.

## Package validation

- Confirm `modrinth.index.json` is at the root of the `.mrpack`.
- Check that the pack name, version, Minecraft version, and Fabric Loader metadata are correct.
- Verify every indexed file has valid SHA-1, SHA-512, and file-size values.
- Include only the index and intended `overrides/` content in the archive; do not add helper folders, scripts, or temporary JARs.
- Import the built `.mrpack` into the Modrinth App as a clean instance.
- Launch and test Voxy, Mod Menu, Text Placeholder API, Chunksmith, and key optimization features.

## Compatibility and permissions

- Check Minecraft and loader compatibility for every mod.
- Complete the current Modrinth permissions workflow for third-party files.
- Do not claim distribution permission without a license or authorization that supports it.
- Remove or replace files that cannot be distributed.

## Project page

- Follow Modrinth's current rules for AI-assisted content and any required disclosure for descriptions or artwork; do not misrepresent how content was made.
- Check the description, categories, version metadata, and changelog.
- Verify Source, Issue tracker, and Wiki/documentation links.
- Test all four GitHub issue forms.
- Be transparent about AI assistance if required by the platform's current rules.

## After publishing

- Verify the public version page and download.
- Keep a backup of the last known-good package.
- Record changes and known issues in the changelog.
- Add recurring fixes to the troubleshooting documentation.

---

<!-- FILE: Support.md -->

# Support and Bug Reports

The Better Voxy GitHub issue tracker is the main place to report bugs and suggest improvements.

## Choose the right form

- [Suggest an additional mod](https://github.com/slydtaz/Better-Voxy/issues/new?template=01-add-mod.yml)
- [Suggest a configuration change](https://github.com/slydtaz/Better-Voxy/issues/new?template=02-settings-change.yml)
- [Report a minor or unknown bug](https://github.com/slydtaz/Better-Voxy/issues/new?template=03-bug-minor-or-unknown.yml)
- [Report a crash or serious issue](https://github.com/slydtaz/Better-Voxy/issues/new?template=04-crash-or-serious-issue.yml)
- [Browse existing issues](https://github.com/slydtaz/Better-Voxy/issues)

## What to include

When relevant, include the Better Voxy version, Minecraft version, Fabric Loader version, steps to reproduce, screenshots, and a relevant log or crash report. For suspected conflicts, mention mods you added, removed, or updated. For configuration failures, list the exact settings changed.

If you do not know which mod is responsible, say so. You do not need to guess.

## Keep reports safe and useful

- Search existing reports before opening a duplicate.
- Use one issue for one main problem.
- Describe what you expected and what happened instead.
- Never share passwords, access tokens, session data, or other secrets.
- Do not upload the entire Minecraft folder, world saves, or mod JARs.

Support is provided on a best-effort basis. Submitting a suggestion does not guarantee that a mod or configuration change will be added.

---

<!-- FILE: Troubleshooting.md -->

# Troubleshooting

This page covers first checks for common issues. For crashes or failures that prevent you from playing, use the serious issue form linked at the bottom.

## The game does not start

1. Confirm the Minecraft and Fabric Loader versions match the Better Voxy release you installed.
2. Let the Modrinth App finish downloading and installing the pack's files.
3. Try starting an unmodified, clean instance.
4. Record the complete error message and the latest log.

## Voxy or distant terrain is not visible

- Confirm Voxy is installed and enabled in the client.
- Allow the world to generate or load terrain data.
- If using Chunksmith, check whether the pre-generation task completed and whether the client received LOD data.
- Run `/csclient status` when supported by your installed Chunksmith version.
- Temporarily disable shaders and extra visual mods to check whether one is involved.

## Low performance or stuttering

- Lower expensive rendering settings gradually.
- Pause a running Chunksmith pre-generation task while diagnosing performance.
- Test without additional mods, shaders, and resource packs installed after the pack.
- Close unnecessary applications and check available memory and disk space.

## A feature from a mod is not working

1. Check the mod's in-game configuration and official documentation.
2. Confirm the relevant option is enabled.
3. Reproduce the issue in a clean instance if possible.
4. Include the mod name and version, what you did, and what you expected to happen.

## Find logs and crash reports

Open the Better Voxy instance folder from the Modrinth App. Common paths include:

- `logs/latest.log` — the latest game log.
- `crash-reports/` — crash report files, when Minecraft created one.

Share only the relevant report or a link to a sanitized log. Remove access tokens, private server addresses, and other personal information. Do not share the entire instance folder or a world save.

## Test for mod conflicts

1. Duplicate the instance so you do not risk your working installation.
2. Reproduce the problem in an unchanged copy of Better Voxy.
3. If the clean instance works, add your extra mods back one at a time.
4. Record which addition or configuration change causes the issue to return.

Do not remove files from the published pack and then treat that modified installation as proof that the original release is broken.

## Where to report

- [Minor or unknown bug](https://github.com/slydtaz/Better-Voxy/issues/new?template=03-bug-minor-or-unknown.yml)
- [Crash or serious issue](https://github.com/slydtaz/Better-Voxy/issues/new?template=04-crash-or-serious-issue.yml)
