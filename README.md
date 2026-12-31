# local-learning-library


A local, offline study-library builder for a mixed folder of PDFs, Word files, Markdown, plain text, images and videos.

**Say: "Turn /materials/my-course into a searchable offline study library, keeping the originals." → you get `Codex-my-course/开始阅读.html` next to the source folder; double-click to read.**


- Built-in full-text search, table of contents, dark mode, bookmarks; works with no network.
- The source folder is read-only: nothing is changed or deleted. Videos stay in place. Document copies go to `Codex-原件归档-my-course/`.
- Requires Python 3.12 (dependencies pinned in `scripts/requirements.txt`). OCR for scanned PDFs uses macOS `swiftc` (Apple Vision); `.doc` files need LibreOffice.

See [README.zh-CN.md](README.zh-CN.md) for the full Chinese documentation and [skills/local-learning-library/SKILL.md](skills/local-learning-library/SKILL.md) for the agent-facing instructions.

## Privacy

Read [Privacy and permissions](PRIVACY.md) before building. Confirm all three directories and any rebuilds. Legacy DOC and OCR require separate approval on macOS. Use a trusted, preverified offline wheel directory.

## Install

```sh
python3.12 -m pip install --no-index --only-binary=:all: --find-links /trusted/wheels -r skills/local-learning-library/scripts/requirements.txt
python3 skills/local-learning-library/scripts/library.py doctor
python3 skills/local-learning-library/scripts/library.py build --source /materials/my-course --output /materials/Codex-my-course --title "My course"
```

## Tests

```sh
python -m unittest discover -s skills/local-learning-library/tests -v
```

## License

MIT — see [LICENSE](LICENSE).
