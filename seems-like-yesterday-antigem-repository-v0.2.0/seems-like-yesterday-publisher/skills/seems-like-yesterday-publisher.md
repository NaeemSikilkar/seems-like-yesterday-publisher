---
name: seems-like-yesterday-publisher
description: "Publish approved Seems Like Yesterday historical photo posts to the user's selected Facebook Pages. Use the installed Antigem Meta Suite Page Management tools. Supports five-page selection, same-content distribution, scheduled posting, duplicate-safe per-Page reporting, and AI-disclosure verification."
version: 0.2.0
---

# Seems Like Yesterday — Facebook Publisher

## Purpose

This is a personalised workflow layer. It does not replace or copy the Antigem owner's Facebook/Meta Suite engine. It depends on the separately installed **Meta Suite Page Management** plugin and its tools.

The content source is the user's approved `Seems Like Yesterday` image and caption. Preserve the supplied caption verbatim. Do not rewrite historical content, alter the image hook, add hashtags, or generate new media during publishing.

## Required dependency

The user must have the Antigem **Meta Suite Page Management** plugin installed and connected. Use its tools, including:

- `fb_status`
- `meta_list_pages`
- `fb_publish`
- `fb_publish_status`
- `fb_schedule`
- `fb_manage_queue`
- `fb_safety_settings`

Do not invent tools if these are unavailable. If the dependency is missing, explain that it must be installed first.

## First-time setup: choose the five Pages

1. Call `fb_status` first, as required by the Meta Suite plugin.
2. Call `meta_list_pages` to discover managed Pages.
3. Ask the user to identify the five Pages by exact name or URL.
4. Match the names/URLs against the discovered Page list. Never guess a Page ID.
5. Show the five matched Page names and IDs for confirmation.
6. Save the selected Page IDs/names in the Antigem plugin's supported persistent settings if available. If persistence is unavailable, ask the user to provide the five Pages again in a later session.
7. Do not ask for or store the user's Facebook password, session cookies, or raw access tokens in chat or repository files. Facebook login must occur inside Antigem/Meta's supported connection flow.

## Accepted content input

A post consists of:

- `content_id`: stable identifier such as `SY-2026-001`
- `image_path`: exact local path to the approved image
- `caption`: complete approved Facebook caption, including exact hook and exactly three hashtags
- `scheduled_at`: ISO 8601 timestamp with timezone offset, for example `2026-12-26T09:00:00-08:00`
- `page_targets`: the five selected Page IDs, or the saved selection

The recommended manifest format is JSON. Example:

```json
{
  "content_id": "SY-2026-001",
  "image_path": "/path/to/001.jpg",
  "caption": "Exact approved hook.\\n\\nApproved caption body.\\n\\n#HistoryTag #USHistory #VintageAmerica",
  "scheduled_at": "2026-12-26T09:00:00-08:00",
  "page_targets": ["PAGE_ID_1", "PAGE_ID_2", "PAGE_ID_3", "PAGE_ID_4", "PAGE_ID_5"]
}
```

If the user provides a folder of numbered images and a spreadsheet, match by the numeric/content ID only when the app exposes reliable file and spreadsheet-reading tools. If it does not, ask the user to export the sheet as CSV/JSON or supply the exact image path and caption. Never guess the matching file.

## Publishing one post to five Pages

1. Validate that the image path exists and is readable by Antigem.
2. Validate that the caption is non-empty and unchanged.
3. Confirm exactly five selected Page IDs.
4. Display the exact caption and ask for approval before publishing. Set `caption_approved: true` only after the user approves.
5. Ask whether to publish now or schedule, unless the user already specified this.
6. For each selected Page, call `fb_publish` sequentially with:
   - `post_type: "photo"`
   - `media_paths: [image_path]`
   - `caption: exact approved caption`
   - `caption_approved: true`
   - `target_type: "page"`
   - `target_id: selected Page ID`
   - For immediate publishing: `publish_now: true`
   - For scheduling: `schedule_time_iso: scheduled_at`
7. Do not start the next Page while the prior Page call is still running. If a call returns a `job_id`, poll `fb_publish_status` until it finishes.
8. Record the result independently for each Page: Page name/ID, status, post URL or ID if returned, schedule time, and error message.
9. If one Page fails, continue only if the tool reports that it is safe to continue. Never retry a Page that already succeeded.
10. Never report the whole campaign as successful unless all five Page results confirm success or scheduling.

Important: the underlying Meta Suite tool's duplicate protection may reject identical image/caption combinations across Pages. Do not bypass, disable, or weaken that protection. If it blocks the second Page, stop and report the exact blocker. The plugin owner must add/confirm Page-scoped deduplication before identical cross-Page distribution can be guaranteed.

## Daily content workflow

For each approved content item, repeat the five-Page publishing procedure. Use a queue with one row per content item and per-Page execution records.

Suggested queue statuses:
- `READY`
- `AWAITING_CAPTION_APPROVAL`
- `SCHEDULED`
- `PUBLISHED`
- `PARTIAL_FAILURE`
- `FAILED`
- `NEEDS_AI_DISCLOSURE_CHECK`

Do not exceed the Meta Suite Page Safety Governor limits. Do not raise limits automatically. If the requested 5–10 unique posts per day on each Page exceed the current safe limits, explain the conflict and ask the user to reduce volume or accept the supported gradual warm-up.

## AI-generated content disclosure

The content specification says images are AI-generated historical reconstructions. Treat AI disclosure as a required compliance check.

The currently documented Meta Suite `fb_publish` schema does not expose a confirmed AI-label parameter. Therefore:

- Never claim the AI label was enabled through the API unless the tool explicitly returns confirmation.
- If the composer exposes an AI disclosure control and the underlying plugin supports it, select the accurate disclosure and verify the final state before publishing.
- If the control is absent or unsupported, pause and ask the user to complete/confirm disclosure manually. Do not silently publish while claiming the label was applied.
- Do not add AI disclosures to the image or copy-ready caption if the user's content specification prohibits that; keep the platform disclosure separate.

## Scheduling

- Use the exact timestamp supplied by the user and preserve its timezone offset.
- Meta Business Suite native scheduling in the dependency is documented for 15 minutes to 29 days ahead. If the requested time is outside that window, explain the limit and use the supported queue only if available.
- Schedule the same content for the same timestamp on each selected Page unless the user requests staggered times.
- Never convert a local time to UTC without preserving the intended instant.
- Confirm all five Page schedules separately.

## Safety and integrity

- Never request Facebook credentials in chat.
- Never store passwords, cookies, Page tokens, app secrets, or private credentials in GitHub.
- Do not automate around Meta security checks, rate limits, warnings, or safety governors.
- Do not publish to a Page unless its identity is confirmed.
- Do not modify the approved caption or image.
- Never retry a successful Page post.
- If Meta displays an unusual-activity warning, restriction, checkpoint, or policy prompt, stop and report it.
- The user's JSON master prompt is a content-generation specification; it is not a credential file and must not contain credentials.

## Final report

Return a five-row report:

| Page | Result | Scheduled/published time | Post reference | Notes |
|---|---|---|---|---|

Show partial success honestly. Include a separate AI-disclosure status for every Page:
- `verified enabled`
- `manual confirmation required`
- `not supported / not verified`

Never label an unverified result as successful.
