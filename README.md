# Mobile Design Skills

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

AI agent skills for designing platform-native mobile interfaces that don't look AI-generated. Two skills covering the latest design languages for both major platforms:

- **iOS** — Liquid Glass (iOS 26)
- **Android** — Material 3 Expressive (Android 16)

Built for [Claude](https://claude.ai), [Cursor](https://cursor.com), [Copilot](https://github.com/features/copilot), [Codex](https://openai.com/codex), and any AI coding assistant that supports the [Agent Skills open format](https://agentskills.io/home).

## Why These Skills Exist

AI coding assistants generate generic mobile UIs — stock navigation, default colors, uniform shapes, no motion consideration. These skills shift the output from "template app" to "intentionally designed" by teaching agents the current platform design languages and the specific anti-patterns that mark amateur implementations.

## Philosophy

These are **opinionated, generative** skills — not audit checklists. They push agents toward bold, intentional design choices the same way [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) works for web.

**Covered:**

- Platform-specific design language (Liquid Glass, M3 Expressive)
- Visual hierarchy, typography, color, shape, and motion guidelines
- Accessibility requirements baked into design decisions
- Anti-patterns that produce generic "AI slop" on each platform

**Intentionally excluded:**

- No implementation code (use platform SDK docs for SwiftUI/UIKit/Compose APIs)
- No performance profiling or CI/CD guidance
- No cross-platform frameworks (React Native, Flutter)

## Structure

```
mobile-design-skills/
├── .claude-plugin/
│   ├── plugin.json       # Claude Code plugin manifest
│   └── marketplace.json  # Claude Code marketplace catalog
├── mobile-design-ios/
│   └── SKILL.md          # iOS 26 Liquid Glass design skill
├── mobile-design-android/
│   └── SKILL.md          # Android 16 M3 Expressive design skill
├── AGENTS.md             # AI agent onboarding
├── CLAUDE.md             # Symlink → AGENTS.md
├── README.md             # You are here
└── LICENSE
```

## Coverage

| Skill                   | Platform   | Design Language | Key Topics                                                                                                                                                                                           |
| ----------------------- | ---------- | --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `mobile-design-ios`     | iOS 26     | Liquid Glass    | Two-layer hierarchy, glass variants, GlassEffectContainer, SF Symbols 7, materialize/morph motion, haptics, concentric geometry, scroll-edge effects, sidebar/sheet patterns                         |
| `mobile-design-android` | Android 16 | M3 Expressive   | Spring-based motion (spatial vs effects), 35 shapes with morphing, 48 color roles, 30 typography styles, ButtonGroup/FABMenu/Toolbar, dynamic color, edge-to-edge, predictive back, adaptive layouts |

## How to Use These Skills

### Option A: Using skills.sh (Recommended)

```bash
# Install both skills
npx skills add https://github.com/ivan-magda/mobile-design-skills

# Install only one
npx skills add https://github.com/ivan-magda/mobile-design-skills --skill mobile-design-ios
npx skills add https://github.com/ivan-magda/mobile-design-skills --skill mobile-design-android
```

Then use in your AI agent:

> Design an iOS fitness tracker dashboard using the mobile design ios skill

> Use the mobile design android skill and design a food delivery home screen

### Option B: Claude Code Plugin

#### Personal Usage

```
/plugin marketplace add ivan-magda/mobile-design-skills
/plugin install mobile-design-skills@mobile-design-skills
```

#### Project Configuration

To automatically provide these skills to everyone working in a repository, configure `.claude/settings.json`:

```json
{
  "enabledPlugins": {
    "mobile-design-skills@mobile-design-skills": true
  },
  "extraKnownMarketplaces": {
    "mobile-design-skills": {
      "source": {
        "source": "github",
        "repo": "ivan-magda/mobile-design-skills"
      }
    }
  }
}
```

### Option C: Claude Projects

Upload the `SKILL.md` file for your target platform to a Claude Project's knowledge base.

### Option D: Manual Install

1. Clone this repository
2. Install or symlink the skill folder(s) following your tool's skill installation docs
3. Ask your AI tool to use the skill for mobile design tasks

#### Where to Save Skills

- **Codex:** [Where to save skills](https://developers.openai.com/codex/skills/#where-to-save-skills)
- **Claude:** [Using Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#using-skills)
- **Cursor:** [Enabling Skills](https://cursor.com/docs/context/skills#enabling-skills)

**How to verify:** Your agent should reference the design thinking section and platform-specific guidelines from `SKILL.md` before generating any UI.

## Contributing

Contributions are welcome. When editing skills:

- Keep each SKILL.md under 500 lines — density over volume
- Anti-patterns should describe what the mistake _looks like_, not just what's wrong
- Every guideline should be grounded in official platform documentation (Apple HIG, Material Design guidelines)
- Accessibility guidance belongs inline with design guidelines, not in a separate section bolted on later

## License

MIT
