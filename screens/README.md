# Screen library

One folder per screen. Each approved change is a new version folder.

```
screens/
  SCR-001-dashboard/
    screen.md          id, base/child links, stories, current version
    v1/
      preview.html     HTML mock-up (Design agent)
      preview.png      screenshot of the mock-up
      spec.md          screen spec (Spec agent)
    v2/
      ...
```

## Rules

- **ID:** `SCR-###-short-name`, never reused.
- **Base / child:** a child screen (e.g. a dialog) lists its base screen; the base lists its children.
- **Versions:** approved versions are frozen. Changes go in a new `vN` folder.
- **Links:** `screen.md` lists every feature that touched the screen and the version it produced.

## screen.md format

```markdown
# SCR-001 Dashboard

- Base: none
- Children: SCR-002-dashboard-filters
- Current version: v1

| Version | Feature | Design | Spec | Notes |
|---|---|---|---|---|
| v1 | 001-feature-name | Approved | Approved | Initial |
```
