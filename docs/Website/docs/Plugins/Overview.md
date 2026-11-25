---
title: Flex plugins
summary: Browse, install, and build extensions for Flex.
order: 1
sdkReference: true
---

## Browse the included plugins

Open **View → Customize** to see the included and installed packages. **Meme Pack** includes reaction cutaways, sound effects, a skill, and a style. **DaVinci Resolve** provides file exchange for supported FCPXML cuts and audio. Flex shows returned edits for review before you apply them.

## Add a plugin

In **Customize**, choose **Add** and enter the plugin’s public GitHub repository URL. Flex previews a compatible stable release that provides matching `plugin.json` and `plugin.zip` assets. Use **Choose local folder** while developing your own package.

Content packages use declarations and assets. Python code packages execute on your computer and require explicit publisher trust. Use code from publishers you trust.

## Build with the Python SDK

Use [Author a plugin](Authoring.md) to try a registration locally. The **References** button opens the public API for this documentation version. Start there when you need the SDK’s registration signatures or the host services available to integrations.
