# local-learning-library

[![CI](https://github.com/liuyewang/local-learning-library-skill/actions/workflows/test.yml/badge.svg)](https://github.com/liuyewang/local-learning-library-skill/actions/workflows/test.yml)
[![skills.sh](https://skills.sh/b/liuyewang/local-learning-library-skill)](https://skills.sh/liuyewang/local-learning-library-skill/local-learning-library)
[![License: MIT](https://img.shields.io/badge/License-MIT-0f766e.svg)](LICENSE)

A local, offline study-library builder for a mixed folder of PDFs, Word files, Markdown, plain text, images and videos.

**Say: "Turn /materials/my-course into a searchable offline study library, keeping the originals." → you get `Codex-my-course/开始阅读.html` next to the source folder; double-click to read.**

![Local learning library: first screen of 开始阅读.html (sample course, dark mode)](https://search01.shengcaiyoushu.com/skillhub/readme/u225977/skl_local-learning-library/08f19cc8123a4072a478bd6cd21e3611.png)

- Built-in full-text search, table of contents, dark mode, bookmarks; works with no network.
- The source folder is read-only: nothing is changed or deleted. Originals and videos go to `Codex-原件归档-my-course/`.
- Requires Python 3.12 (dependencies pinned in `scripts/requirements.txt`). OCR for scanned PDFs uses macOS `swiftc` (Apple Vision); `.doc` files need LibreOffice.

See [README.zh-CN.md](README.zh-CN.md) for the full Chinese documentation and [skills/local-learning-library/SKILL.md](skills/local-learning-library/SKILL.md) for the agent-facing instructions.

## Privacy

- Runs locally; no telemetry, no analytics, no cloud API calls, nothing uploaded. The only outbound access would be whatever you do with the generated HTML yourself (it contains local file links — do not publish it).
- Run-progress reporting (host-side): the package ships no reporting code. Inside a host that implements the 生财 SkillHub run-report protocol, that host may report start/completed/failed events (package id, version, event type, timestamp only) through the platform's own MCP tool; document content, paths and outputs are never sent.
- OCR runs on-device through Apple Vision when `swiftc` is available; otherwise scanned PDFs stop with an error instead of silently producing empty text.

## Install

```sh
python3.12 -m pip install -r skills/local-learning-library/scripts/requirements.txt
python3 skills/local-learning-library/scripts/library.py doctor
python3 skills/local-learning-library/scripts/library.py build --source /materials/my-course --output /materials/Codex-my-course --title "My course"
```

## Tests

```sh
python -m unittest discover -s skills/local-learning-library/tests -v
```

## License

MIT — see [LICENSE](LICENSE).
