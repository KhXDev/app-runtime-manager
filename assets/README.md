# Assets

The docs reference these files by name. Add a file with the matching name here
and it appears in place, no markdown edits needed.

## Asset list

| Filename | Type | Used in | Shows |
| --- | --- | --- | --- |
| `library.png` | still | README (hero, top) | The library page: managed projects as cards with health dots |
| `architecture.png` | diagram | README + docs/architecture.md | The high-level architecture diagram |
| `import-launch-stop.gif` | clip | README, "See it in action" | Importing a folder, launching it, and stopping it |
| `smoke-tests.gif` | clip | README, "See it in action" | The smoke-test suite running on the Diagnostics page |
| `privacy-posture-edit.gif` | clip | README, "Privacy, made visible" | Editing a project's privacy posture |
| `privacy-posture-overview.png` | still | docs/decisions.md | The Privacy Posture page |
| `privacy-posture-detail.png` | still | docs/decisions.md | A project's posture in detail |

## Capture conventions

Clips are converted to GIF so they autoplay in the README and in local preview.
The conversion used:

```sh
ffmpeg -i input.mp4 \
  -vf "fps=12,scale=1280:-1:flags=lanczos,split[s0][s1];[s0]palettegen[p];[s1][p]paletteuse" \
  -loop 0 output.gif
```

Standards the captures follow:

- Keep the native macOS window chrome in frame, traffic-light buttons and the
  menu-bar clock, so the timestamp reads as authentic.
- Keep the real `localhost:PORT` URL visible when an app launches.
- Leave the cursor and real latency in; nothing's sped up. The health-gate pause
  is the feature working, not dead time to cut.
- Use a clean library of a few recognisable sample apps; nothing private.
- Capture at 2x / Retina, then downscale so text stays crisp.
- Keep each GIF under ~5 MB so the README stays fast to load.
