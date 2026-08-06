# .github

Organisation-level GitHub configuration for **Cleaner Code**.

## `profile/README.md`

Renders as the organisation's landing page at
[github.com/Cleaner-Code](https://github.com/Cleaner-Code). GitHub only picks it
up from a **public** repository named `.github`, at exactly that path — moving
or renaming the file removes the page without any error.

Changes go through a pull request like anywhere else. The rendered result can be
previewed on the branch before merging: open `profile/README.md` on the PR and
use GitHub's own markdown preview.

## What else can live here

GitHub falls back to this repository for community health files a project does
not define itself — `CONTRIBUTING.md`, `SECURITY.md`, issue and pull request
templates, `CODE_OF_CONDUCT.md`. Nothing of that is set up yet; add it here when
it should apply org-wide rather than per repository.
