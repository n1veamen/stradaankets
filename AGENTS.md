# Instructions for coding agents

## Project purpose

This repository hosts the STRADA forms page on GitHub Pages. `index.html` is the browser tool for preparing a page. `ankety.html` is the published page and is served at `/ankety.html`.

## Source of truth and publishing

- The currently published data is in the root `ankety.html`.
- The browser tool in `index.html` starts without embedded form data. Keep it that way; do not add real forms or personal data as defaults.
- The local workspace may have a raw `ankety` file and Python parser scripts. They are not part of this GitHub repository and must not be committed or pushed.
- To update the site, replace only `ankety.html` with the generated page, then commit and push to `main`. GitHub Pages publishes from the root of `main`.
- Do not add a Pages Actions workflow unless the user asks. Branch-based Pages is already configured.

## Editing rules

- Keep all HTML and Markdown files UTF-8. Check Russian text in the file itself; PowerShell console output may display UTF-8 incorrectly.
- Preserve the existing visual style and standalone HTML behavior.
- The tool's download filename must remain `ankety.html`.
- Keep the link from the tool to `ankety.html` working.
- Do not change or publish questionnaire contents unless the user asks.
- Do not commit `.venv`, `__pycache__`, `parsed_forms.txt`, raw questionnaire files, or local Python scripts.

## Workflow

When asked to publish new forms:

1. Build the updated `ankety.html` from the user's current source using the existing workflow.
2. Update only the repository's `ankety.html`.
3. Push the commit to `main`.
4. Unless the user asks for verification, report the commit and stop; do not wait for a Pages build.

When asked to edit the browser tool, update `index.html`, preserve UTF-8, and push that file to `main` if publication is requested.
