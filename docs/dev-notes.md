# Dev Notes

Orientation for working on the uzay project.

## Layout

- `src/` — source modules composed into the final page.
- `dist/` — generated output; do not edit by hand.
- `assets/` — non-code assets used by the build.
- `index.html` — the entry page; `build.py` produces the deployable output.

## Workflow

1. Edit `src/` and/or `assets/`.
2. Run `build.py` to regenerate `dist/`.
3. Verify the result locally by opening `index.html`/`dist` output.

Nothing built yet in terms of tooling beyond `build.py` — keep it that way until the pain is real.
