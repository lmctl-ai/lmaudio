# AGENTS.md

lmaudio is a static executable for audio synthesis, physical models, filters, effects and analysis, scripted from lmscript. This public repository holds only the README, docs, images, audio, examples and install scripts (MIT, `LICENSE-examples`). Implementation source lives privately in `lmctlhq/lmaudio`; do not look for it here.

Start with the [durable memory index](durable-memory/index.md) for repository context and verified checks.

## Relationships

```repo-map
repo: lmctl-ai/lmaudio
depends_on: lmctl-ai/lmctl, lmctl-ai/lmdraw, lmctl-ai/lmplot
docs_for: lmctlhq/lmaudio
```


## Layout

- `README.md`: gallery; every picture and WAV comes from an example.
- `examples/*.lms`: self-checking lmscript programs; each writes `images/<name>.png` and `audio/<name>.wav`.
- `docs/images`, `docs/audio`: generated gallery assets.
- `scripts/check-host-flag-spelling.py`, `scripts/install-hosts.sh`: helper scripts.
- `.github/workflows/public-ci.yml`: the only CI; do not edit it as part of docs work.

## Rules for agents

- Run an example from an empty directory: `lmscript examples/<name>.lms`.
- Keep WAV files small (16-bit mono, 22.05 kHz, under 200 KB).
- When adding an example, add its image and caption to the README gallery.
- Do not commit secrets or generated scratch output. Markdown only, no emoji.
- Product docs: https://www.lmctl.com/tools/lmaudio/
