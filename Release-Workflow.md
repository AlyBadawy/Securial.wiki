# Release Workflow for Parallel Minor and Major Versions

This document describes the workflow for managing parallel work on minor and major versions in `securial`. It enables releasing new features and breaking changes independently, while keeping the `main` branch always up to date with the latest stable release.

---

## 1. Branching Strategy

- **main**: Always reflects the latest stable release (e.g., v1.0.2, v1.1.0, v2.0.0, etc.).
- **release/1.x**: Long-lived branch for all 1.x releases (minor and patch changes).
- **release/2.x**: Long-lived branch for all 2.x releases (major/breaking changes).
- **feature/***: Short-lived branches for individual features or fixes, branched off the appropriate release branch.

```
main
│
├── release/1.x  ← All 1.x features (backward compatible)
│     └── feature/awesome-feature
│
└── release/2.x  ← All breaking changes (v2 work)
      └── feature/breaking-change
```

---

## 2. Development Flow

- For **backward-compatible changes** (to be released as 1.1, 1.2, etc.):
  - Branch from `release/1.x`
  - Create a PR back into `release/1.x`
- For **breaking changes** (to be released as 2.0, 2.1, etc.):
  - Branch from `release/2.x`
  - Create a PR back into `release/2.x`

---

## 3. Merging Workflow

- **Release branches** are periodically merged _forward_ into each other:
    - **From lower to higher**: When you finish a patch or minor on `release/1.x`, merge those changes into `release/2.x` (so 2.x gets all non-breaking improvements).
- **main** is updated only when you are ready to release:
    - Merge `release/1.x` into `main` for 1.x releases.
    - Merge `release/2.x` into `main` for 2.x (major) releases.

---

## 4. Releases & Tagging

- Tag releases on `main` after merging from the release branch.
- This keeps `main` always at the latest release, regardless of major/minor.

---

## 5. Summary Table

| Branch         | Purpose                                | Merge into        |
|----------------|----------------------------------------|-------------------|
| main           | Latest stable release                  | n/a               |
| release/1.x    | All 1.x features & fixes (non-breaking)| main, release/2.x |
| release/2.x    | Breaking changes for v2                | main              |
| feature/*      | Feature/fix branches                   | release/1.x or 2.x|

---

## 6. Visual Diagram

```
main
 ↑
 │          (merge for release)
release/1.x↔ release/2.x
 ↑         ↑
 |         |
feature/*  feature/*
```

---

## 7. Key Points

- **Never merge `release/2.x` into `release/1.x`** (to avoid introducing breaking changes to 1.x).
- **Always merge up**: `release/1.x` → `release/2.x` → `main`.
- **Keep `main` clean and release-only**.

---

## 8. Recommended Practices

- Use GitHub milestones for 1.1, 2.0, etc.
- Use labels to mark PRs as "breaking" or "minor".
- Protect `main` and release branches to require code review and passing CI before merging.

---

**This workflow keeps each release line isolated, enables parallel work for features and breaking changes, and ensures `main` is always the canonical, up-to-date release branch.**