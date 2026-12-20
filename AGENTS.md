# Mobile Design Skills

This repository contains two opinionated mobile design skills — one for **iOS Liquid Glass** (iOS 26) and one for **Android Material 3 Expressive** (Android 16). Each skill guides creation of distinctive, platform-native app interfaces that avoid the generic "template app" aesthetic.

## Repo Structure

```
AGENTS.md                              ← you are here (repo-level agent onboarding)
CLAUDE.md -> AGENTS.md                 ← symlink for Claude Code compatibility
README.md                              ← human-facing documentation
RELEASING.md                           ← maintainer release guide
LICENSE
.claude-plugin/
  marketplace.json                     ← Claude Code marketplace catalog
plugin/
  .claude-plugin/
    plugin.json                        ← Claude Code plugin manifest
    icon.png                           ← Claude Directory icon
  skills/
    mobile-design-ios/
      SKILL.md                         ← iOS design skill (Liquid Glass, SwiftUI, UIKit)
    mobile-design-android/
      SKILL.md                         ← Android design skill (M3 Expressive, Jetpack Compose)
```

## How to Use

Each `SKILL.md` is self-contained with no external references directory. Pick the skill matching your target platform:

- **`plugin/skills/mobile-design-ios/SKILL.md`** — iOS 26 Liquid Glass design language, SwiftUI and UIKit patterns
- **`plugin/skills/mobile-design-android/SKILL.md`** — Android 16 Material 3 Expressive, Jetpack Compose patterns

## Plugin validation

The marketplace points to `./plugin`. Use `plugin` as the plugin path in Claude Directory. Keep repository instructions and tests outside this folder.

Run both checks from the repository root.

```bash
claude plugin validate --strict .
claude plugin validate --profile directory --strict ./plugin
```

## Releases

Follow [RELEASING.md](RELEASING.md) for version bumps, signed Git tags and GitHub Releases. Keep the plugin and marketplace versions in sync.
