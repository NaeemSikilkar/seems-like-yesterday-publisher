# Seems Like Yesterday — Facebook Publisher

A personalised Antigem workflow plugin for the **Seems Like Yesterday** Facebook brand.

## What it does

- Lets the user select five managed Facebook Pages.
- Accepts an approved image path and its exact approved caption.
- Publishes the same image/caption to each selected Page.
- Supports immediate publishing and scheduled publishing.
- Tracks each Page's result independently.
- Requires explicit caption approval before publishing.
- Treats Meta AI-content disclosure as a separate verification requirement.

## Important dependency

This package is a **workflow/skill layer**, not a replacement Facebook browser engine. It requires the Antigem **Meta Suite Page Management** plugin and its supported tools (`fb_status`, `meta_list_pages`, `fb_publish`, `fb_publish_status`, etc.).

The reference implementation is owned by `Dipeshkrydv/antigem_plugins`. This custom package does not copy its worker code. It uses the documented integration points as a dependency.

## Current limitations to validate in Antigem

1. The documented `fb_publish` tool supports `target_type="page"`, `target_id`, `media_paths`, `caption`, `caption_approved`, and `schedule_time_iso`.
2. The tool's documented `fb_publish_batch` item schema does not include a per-item Page target. This workflow therefore routes each Page as a separate, sequential `fb_publish` call.
3. The Meta Suite plugin includes duplicate-content protection. It may reject the same image/caption repeated across different Pages. This must be tested. Do not bypass the guard; Page-scoped duplicate handling may require a change by the base plugin owner.
4. The documented `fb_publish` schema does not expose a confirmed AI-generated-content disclosure parameter. The plugin must not claim the AI label is enabled unless the platform/tool confirms it.
5. Reading an arbitrary folder and Excel workbook depends on Antigem's available file tools. If spreadsheet parsing is unavailable, export the content sheet as CSV/JSON or provide exact paths and captions.

## Suggested content manifest

See `templates/content_manifest.example.json`.

## Install

1. Create a new GitHub repository under your own account, for example `seems-like-yesterday-publisher`.
2. Upload the contents of this package to the repository root.
3. In Antigem, add/import your repository as a custom plugin source using the installation method supported by your Antigem version.
4. Install the base **Meta Suite Page Management** plugin as well.
5. Run the setup prompt and select the five managed Pages.
6. Test with one post using dry-run/preview first. Then publish to one Page, verify the result, and only then test all five.

The GitHub repository creation step must be done by the account owner if the connected GitHub integration does not expose repository creation. Never place Facebook passwords, cookies, tokens, or Meta app secrets in this repository.

## License and attribution

This custom workflow documentation is original. The referenced Antigem owner's repository is a separate project. Review its MIT license and the Antigem plugin marketplace rules before redistributing any of its source code. This package does not include copied owner code.
