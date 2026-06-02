# New Epic Checklist

Use this when creating a new epic under `epics/`.

## Naming
- [ ] Folder named `EPIC-[ID]_[short-kebab-name]` using your work-tracker Epic ID.
- [ ] Epic `README.md` created (see below).

## Epic README must contain
- [ ] One-paragraph summary of the initiative and the problem it addresses.
- [ ] Link to the work-tracker Epic.
- [ ] List of child features (with IDs) and their status.
- [ ] Which constitutional principles are most relevant / at risk for this epic.

## Before adding features
- [ ] Confirmed this work belongs to an epic and not directly under `epics/` as a standalone feature.
- [ ] Each feature gets its own `FEATURE-[ID]_[short-name]/` folder.
- [ ] Each feature folder is seeded from `_templates/feature_template/`.

## Definition of "Ready for Engineering" (per feature)
- [ ] All five feature documents exist.
- [ ] `product-spec.md` has passed a constitutional alignment check.
- [ ] `product-spec.md` has been approved via pull request.
