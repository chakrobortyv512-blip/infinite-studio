# Infinite Studio v0.1

A phone-friendly PWA foundation, independent from LifeOS.

## Included
- Mobile-first dashboard
- New project creation
- JSON production-package import
- Scene list and planned runtime
- Export current project as JSON
- Basic offline caching

## Important limitation
This is a project-management/import prototype. It does not generate video, audio, or images. Local AI generation requires a compatible computer/GPU and model setup in a later phase. No unlimited generation is available in this prototype.

## Run
Open `index.html` in a browser for a quick preview. For installable PWA behaviour, serve the folder over HTTPS (for example, publish it as a separate GitHub Pages repository).

## ChatGPT package format
Use `sample-production-package.json` as the structure example. Each scene can include:
- `title`
- `duration_seconds`
- `visual_prompt`
- `narration`

Other top-level fields include title, language, format, target_runtime_minutes, resolution_target and aspect_ratio.
