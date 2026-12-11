# Seedance Video Prompt Library

Explore **802 Seedance video examples** with their generated clips and full prompts. Browse by creative use case, study how prompts describe a scene, and adapt the ideas for your next video.

This library is for AI video creators, filmmakers, marketers, designers, social media teams, and anyone learning to write more specific video prompts. It helps you move from a broad idea to concrete references for camera work, action, pacing, style, and sound.

## Preview a case

[![Watch the Selfie-Style Skincare UGC Ad](https://cdn.lipsync.video/lipsync/cdn/feature-case/997cf543-fe76-474c-bf5f-17c6eca43431/cover.jpg)](https://cdn.lipsync.video/lipsync/cdn/feature-case/997cf543-fe76-474c-bf5f-17c6eca43431/generate.mp4)

**Selfie-Style Skincare UGC Ad** · 9:16 · 1080p · 16s · Seedance 2.5 · [Watch the video](https://cdn.lipsync.video/lipsync/cdn/feature-case/997cf543-fe76-474c-bf5f-17c6eca43431/generate.mp4) · [See the full prompt](02_Beauty_Fashion.md#2-selfie-style-skincare-ugc-ad)

## Featured examples

| Use case | Example |
|---|---|
| **People & lifestyle** | [Seoul Summer Night Vlog](02_Beauty_Fashion.md#3-seoul-summer-night-vlog) · 16:9, 1080p, 30s |
| **Music video** | [iPhone-shot Street Dance Music Video](11_Music_Performance.md#5-iphone-shot-street-dance-music-video) · 16:9, 480p, 15s |
| **Stylized character action** | [Braided Swordswoman Breaks Out of the Letterbox Frame](10_Animation_Stylized.md#2-braided-swordswoman-breaks-out-of-the-letterbox-frame) · 16:9, 1080p, 30s |

Each example links to its category entry, where you can watch the clip, open the full prompt, and check the source post and generation details.

## Browse by category

| Category | Cases | File |
|---|---:|---|
| Advertising & Products | 88 | [Browse](01_Advertising_Products.md) |
| Beauty & Fashion | 175 | [Browse](02_Beauty_Fashion.md) |
| Lifestyle & Vlogs | 82 | [Browse](03_Lifestyle_Vlogs.md) |
| Film & Narrative | 32 | [Browse](04_Film_Narrative.md) |
| Action & Adventure | 115 | [Browse](05_Action_Adventure.md) |
| Fantasy & Sci-Fi | 61 | [Browse](06_Fantasy_Sci_Fi.md) |
| Horror & Suspense | 13 | [Browse](07_Horror_Suspense.md) |
| Comedy & Plot Twists | 39 | [Browse](08_Comedy_Plot_Twists.md) |
| Food & Cooking | 24 | [Browse](09_Food_Cooking.md) |
| Animation & Stylized | 117 | [Browse](10_Animation_Stylized.md) |
| Music & Performance | 9 | [Browse](11_Music_Performance.md) |
| Education & Knowledge | 1 | [Browse](12_Education_Knowledge.md) |
| Other | 46 | [Browse](13_Other.md) |
| **Total** | **802** | |

## JSON data

Download or load the library as UTF-8 JSON from `data/`:

| File | Contents |
|---|---|
| [prompts.json](data/prompts.json) | All 802 cases with full prompts, media links, source attribution, and generation settings. |
| [categories.json](data/categories.json) | The 13 categories, their IDs, Markdown files, and case counts. |
| [metadata.json](data/metadata.json) | Dataset description, schema version, file references, totals, and content rights. |

`prompts.json` and `categories.json` contain arrays. Join each prompt's `category_id` to a category's `id`. Prompt `id` values come from the media case IDs; `source_file` and `source_index` (the case number in its Markdown heading) locate the original entry. Each record includes `title`, `prompt`, `video_url`, `cover_url`, `aspect_ratio`, `resolution`, numeric `duration_seconds`, a `models` array, and `source_url`. `published_at` uses ISO 8601 with its original UTC+08:00 offset, or `null` when the source has no publication date.

Paths in `metadata.json.files` are relative to `data/`. Category `file` and prompt `source_file` paths are relative to the repository root.

The category Markdown files are the source of truth. When contributing cases or corrections, update the JSON exports and counts to match. The same content rights described below apply to these exports.

## How to use the library

1. Choose a category that matches your project or the style you want to explore.
2. Select **Watch video** to see the generated result and review its model, aspect ratio, resolution, and duration.
3. Expand **Show full prompt** to inspect the prompt. Select and copy the text in the code block, then adapt it to your subject, setting, action, and visual style.
4. Follow **Original post** to view the creator's source post and context.

Prompts are references, not guaranteed recipes. Results can vary with the model, settings, and input assets.

## Contribute

Suggest a correction or a new case by opening a GitHub issue, or submit a pull request that adds the case to the closest category file. Include:

- A descriptive English title and the complete prompt.
- A working video link and cover image, when available.
- The model, aspect ratio, resolution, duration, publication date, and original post link when known.
- A note confirming that you created the material or have permission to share it.

Please keep attribution and source links intact. For broken links, corrections, or removal requests, open an issue with the case title and category.

## Sources and content rights

This repository indexes examples from creators and links to their original posts. The prompts, videos, images, names, and other materials remain the property of their respective creators or rights holders. Inclusion in this library does not grant permission to reuse or redistribute those materials. Check the source and obtain any permissions you need before reusing a prompt or media asset. Contact the repository maintainers through a GitHub issue to report attribution problems or request removal.

## Create with Lipsync

[Lipsync](https://lipsync.video/ai-video?utm_source=github&utm_medium=readme&utm_campaign=seedance_prompt_library) brings AI video creation and lip sync tools together for creators making scenes, ads, performances, and social videos. Explore Lipsync when you are ready to turn an idea or reference into a video.

---

This library is maintained by the Lipsync team. Seedance is a model family; this repository is a community reference collection and is not affiliated with or endorsed by its model provider.
