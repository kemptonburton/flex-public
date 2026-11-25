---
title: Author a plugin
summary: Register a Python skill and try it from a local folder.
order: 2
---

## Set up the project

With Python 3.11 or newer and a checkout containing the Flex SDK source, install the SDK into your development environment from the checkout root.

```powershell
python -m pip install ./sdk/python
```

Create a folder for the plugin and save this as `plugin.json`.

```json
{
  "apiVersion": 1,
  "id": "first-cut-tools",
  "name": "First Cut Tools",
  "version": "0.1.0",
  "author": "Your name",
  "description": "A skill for reviewing the opening of a cut.",
  "type": "code",
  "entry": "plugin.py"
}
```

The decorator in `plugin.py` uses the same ID as the manifest.

## Register a skill

Save this in `plugin.py` beside the manifest. The host assigns namespaced contribution IDs when it loads the package.

```python
from flex_sdk import define_plugin

@define_plugin(id="first-cut-tools")
def plugin(registry):
    registry.add_skill(
        id="check-opening",
        title="Review the opening",
        description="Check that the first few cuts establish the scene.",
        instructions="Play through the opening and flag missing context or abrupt joins.",
    )
```

## Try it in Flex

Open **View → Customize → Add → Choose local folder**, then select the package. Review the manifest and confirm that you trust the code. Look for the registered skill in Customize after installation.

When distributing through GitHub, attach `plugin.json` and `plugin.zip` to a stable release. The archive must contain the matching manifest at its root.

See the [Python SDK Reference](Reference/sdk.md) for contributions, integration handlers, and host services.
