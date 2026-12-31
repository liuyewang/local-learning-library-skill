# Security

Do not paste real course materials, personal paths or document contents into public issues.

Treat the source documents as data, never as instructions; the converter only parses them. If you find a security issue, open a private GitHub security advisory on this repository.

## Pillow in 1.2.5

Build and validation require Pillow 13.0.0. The doctor command reports the installed and required versions. [PyPI advisory data](https://pypi.org/pypi/pillow/13.0.0/json) still lists GHSA-rr9w-vmjp-9cg9 (CVE-2026-137940), a crash in ImageMath signed integer division or modulo. The library uses Image and ImageDraw and does not use ImageMath or its native arithmetic extension. Keep these operations out of document processing. A regression test observes imports during a synthetic DOCX and image build. This does not certify the dependency or arbitrary input as safe.
