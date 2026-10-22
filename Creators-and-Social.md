# Creators and social

Size presets and a carousel exporter for posts, slides and video thumbnails. Ask for a preset by name, for example *"draw this as a social-portrait"*, or describe where it will go (*"for a LinkedIn carousel"*, *"YouTube thumbnail"*).

## Size presets

| Preset | Size | Use it for |
|---|---|---|
| `social-square` | 1080×1080 | Instagram and LinkedIn feed posts; the carousel default |
| `social-portrait` | 1080×1350 (4:5) | Feed posts that take more of the screen. The one size exempt from the 4px grid, because feeds need exactly 4:5 |
| `social-story` | 1080×1920 (9:16) | Stories, Reels and Shorts covers. The top and bottom 250px stay clear for the platform's own UI |
| `video-thumbnail` | 1280×720 (16:9) | YouTube thumbnails. Uses a larger `thumbnail` type ramp, so labels stay readable at about 320px wide |
| `social-og` | 1200×632 (about 1.9:1) | Link previews on X, LinkedIn and Open Graph cards. Keep the outer 64px clear, because platforms crop unpredictably |

Thumbnails work best with few words: one claim, at most 3 to 5 large labels.

## Carousel export

```bash
/inkline:export-diagram overview.html --carousel=social-portrait
```

or directly:

```bash
python skills/inkline/scripts/export_carousel.py step1.html step2.html step3.html --preset social-square --pdf
```

- **Several HTML files** give one slide each, in the order given.
- **One HTML file** gives a progressive reveal, one slide per `data-step` marker in the diagram. A diagram without steps is refused rather than split by guesswork.
- `--pdf` also writes one multi-page PDF, which LinkedIn accepts as a document carousel.
- `--scheme dark`, `--scale`, `--background RRGGBB` and `--out-dir` work as you would expect.

Carousel export needs Playwright, like PNG.

## Good fits

| Audience | Try |
|---|---|
| Explainer channels | [Sequence](Diagram-Types#sequence) or [Loop](Diagram-Types#loop) as a step-by-step carousel |
| Founders and CEOs | [Now / next / later roadmap, OKR tree](Semantic-Patterns), [Waterfall](Diagram-Types#waterfall) |
| Scientists | [Study flow (PRISMA / CONSORT)](Semantic-Patterns), [Line chart](Diagram-Types#line-chart), [Scatter plot](Diagram-Types#scatter-plot) |
| Engineers | [Architecture](Diagram-Types#architecture), [Threat model](Semantic-Patterns), [Deployment](Diagram-Types#deployment) |

<img src="images/sequence.png" width="560" alt="Sequence diagram example">
