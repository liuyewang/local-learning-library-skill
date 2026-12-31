# Changelog

## 1.2.5

- Validate both src and href on the same element, including modified pages.
- Require Pillow 13.0.0 during builds and validation. Document the remaining ImageMath advisory and test that image conversion does not load its arithmetic engine.

- Removed channel policy and events from the general package. Restricted reader markup, local paths, helper processes and rebuild cleanup. Failed validation now exits nonzero. See PRIVACY.md for the offline scope.

## 1.2.4

- Privacy wording now discloses host-side run-progress reporting explicitly (the package ships no reporting code), resolving the contradiction that Snyk flagged as E004 on skills.sh.

## 1.2.3

- Unified versioning: continues ClawHub's 1.2.2 line and aligns GitHub (was 0.1.4) with SkillHub at 1.2.3.
- Fixed the Python 3.12 download link in SKILL.md (it was wrapped in full-width parentheses and got mangled on rendered pages).
- English README: CI and skills.sh badges plus the real-run screenshot; Chinese README: badges.

## 0.1.4

- Search, learning-record and correction pages now use the course title instead of a fixed app name; the search box placeholder is now generic.
- Added a regression test for the secondary page titles.

## 0.1.3

- SkillHub README with a real-run screenshot (dark mode reader).

## 0.1.2

- Earlier packaging and reliability fixes.
