# projects-site

Source for the case-study site. The published site at https://mrrishit909.github.io/projects/ (repository `projects`) is an earlier build; this branch holds a redesign that has not been published.

## Build

```
python3 build.py
```

`build.py` uses the Python standard library only. It turns every `<slug>/project.json` into `<slug>/index.html`, rebuilds the root index and the full list (`all.html`), and refuses a project that is missing a required field or brings its own styling. The built HTML is committed, so GitHub runs nothing.

## Layout

- `<slug>/`: one folder per project: `project.json`, `cover.jpg`, the built `index.html`, and a `demo/` folder where the project has a live demo.
- `PRODUCT.md`, `BRIEF.md`: what the site is for and the current design brief.
- `design/`, `docs/`: art direction, review notes and evidence.
- `tools/`: helper scripts for posters, social images and packaging.
- `publish.sh`: pushes a local project folder to its own GitHub repository after a secret and file-size check.
