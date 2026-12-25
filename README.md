# Seems Like Yesterday — AntiGem plugin repository

This is a public AntiGem plugin repository. Add it in **Settings → Custom AntiGem Plugins → Repositories** using:

`NaeemSikilkar/seems-like-yesterday-publisher`

Install **Seems Like Yesterday Publisher** from the list.

## Dependency

This is a **skill-only** plugin. It supplies the brand-specific workflow, not a Facebook browser automation worker. Install the separate **Meta Suite Page Management** plugin from `Dipeshkrydv/antigem_plugins` and connect both plugins to the same AntiGem agent. The base plugin supplies tools such as `fb_status`, `meta_list_pages`, `fb_publish`, `fb_publish_status`, `fb_manage_queue` and `fb_safety_settings`.

## Repository structure

- `antigem-plugins.json`: AntiGem repository index.
- `seems-like-yesterday-publisher/manifest.json`: valid skill-only plugin manifest.
- `seems-like-yesterday-publisher/skills/seems-like-yesterday-publisher.md`: publishing workflow.
- `seems-like-yesterday-publisher/skills/seems-like-yesterday-publisher/`: detail files the skill can read.

No Facebook credentials, access tokens, cookies or passwords belong in this repository.
