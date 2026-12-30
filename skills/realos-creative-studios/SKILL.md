---
name: realos-creative-studios
description: Create Digital Showcase landing pages, print-ready A4 PDF Brochures, multi-platform Ads (Single Image, Video, Carousel + Profession targeting), and AI Property Videos with safe confirmation before live publishing.
---

# Real-OS Creative Studios (Showcase, PDF Brochure, Ads & Video)

Use this workflow when building buyer-facing marketing assets and publishing approved ad creatives.

## Step-by-Step Workflow

### 1. Digital Showcase Builder (`/p/{slug}`)
1. Inspect existing showcases via `list_showcase_pages(property_id)`.
2. Launch generation via `launch_showcase_generation(brand_name=..., property_id=..., starting_price=..., bhk=..., location=...)`.
3. Poll progress with `wait_for_task(task_id=project_slug, section='showcase', max_wait_seconds=30)`.
4. Once `status='published'`, fetch details via `get_showcase_page(project_slug)` (leave `include_html=false` unless editing code) and return the live showcase path `/p/{slug}`.

### 2. Printable PDF Brochure Studio
1. Call `launch`/generate via `generate_pdf_brochure(property_id=..., title=..., custom_content=..., theme_style=...)`.
2. Poll progress via `wait_for_task(task_id=brochure_id, section='pdf_brochure', max_wait_seconds=30)` or list completed PDFs with `list_pdf_brochures(property_id)`.
3. Promote a completed PDF to become the property's primary campaign attachment using `set_default_pdf_brochure(brochure_id)`.

### 3. AI Ads Runner (Single Image, Video & Carousel)
1. Call `launch_ad_campaign_draft` with:
   - `creative_format`: `'SINGLE_IMAGE'`, `'CAROUSEL'`, or `'AI_VIDEO'`
   - `target_professions`: optional list of target buyer professions (e.g., `["Founders & CXOs", "Senior Tech Leaders", "NRI Investors"]`)
   - Safe `execution_mode='draft_paused'` by default.
2. Poll via `wait_for_task(task_id=campaign_id, section='ads', max_wait_seconds=30)`.
3. Review generated `ad_copies` (Facebook, Instagram, Google, LinkedIn) and `carousel_cards` via `get_ad_campaign`.
4. **Live Publishing Safety Gate:** Only call `publish_ad_campaign(..., confirm=true)` after the user reviews the copy/visuals and approves publishing to Facebook, Instagram, or Meta Ads Manager.

### 4. AI Property Video Studio
1. Start synthesis with `generate_property_video(property_id, prompt=..., aspect_ratio=..., target_duration=...)`.
2. Track progress via `wait_for_task(task_id=video_id, section='video', max_wait_seconds=30)` and check results with `get_property_video(video_id)`.
