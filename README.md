# Pixel Farming RPG Maker

English manual and public support resources for **Pixel Farming RPG Maker**, a cozy farming game kit with a
no-code Studio for Unity 6.

- Documentation: https://hyunter777.github.io/pixel-farming-maker-docs/
- Quick start: https://hyunter777.github.io/pixel-farming-maker-docs/quick-start/
- Q&A: https://github.com/hyunter777/pixel-farming-maker-docs/discussions/categories/q-a
- Bug reports: https://github.com/hyunter777/pixel-farming-maker-docs/issues
- Publisher website: https://www.flycat.co.kr

This repository contains documentation and support templates. The Unity project, the product implementation,
the pixel art, the sound effects, packages and font files are excluded. Building the manual does not require
Unity or product source.

## Build and preview

Use Python 3.12 and a local virtual environment. Run from the directory containing this README and `mkdocs.yml`:

```powershell
python -m venv .venv
.venv/Scripts/python.exe -m pip install -r requirements.txt
.venv/Scripts/python.exe scripts/build.py
.venv/Scripts/python.exe -m mkdocs serve
```

On Linux/macOS use `.venv/bin/python`. The build runs `mkdocs build --strict` and checks the public file allowlist,
local links and anchors.

## Support

See [SUPPORT.md](SUPPORT.md). Use Q&A for usage questions and Issues for reproducible bugs. Do not post the
purchased package or private information.

## Publication

The Pages source is **`gh-pages` at `/`**, published with `scripts/deploy_pages.py --approved`.
`deployment/pages-workflow.yml` is a dormant manual workflow template kept outside `.github/workflows`.
`deployment/welcome.md` is the Discussions announcement. Nothing is published until the publisher asks for it.

Copyright (c) 2026 FlyCat. See [LICENSE](LICENSE) and the manual's [support and licenses](docs/en/support.md).
