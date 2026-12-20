# Releasing Mobile Design Skills

Release `mobile-design-ios` and `mobile-design-android` together as `mobile-design-skills`. The repository has no release workflow in GitHub Actions. Maintainers manage the manifests, Git tags and GitHub Releases separately.

## Prepare the version

1. Pick the next version for a plugin update. Set the same `X.Y.Z` in both files in the same change.

   | File | Field |
   | --- | --- |
   | `plugin/.claude-plugin/plugin.json` | `version` |
   | `.claude-plugin/marketplace.json` | `version` on the entry named `mobile-design-skills` in `plugins` |

   [Claude Code reads the plugin manifest first](https://code.claude.com/docs/en/plugins/marketplace-reference). Bump the version when shipping changes to the plugin, including packaging changes, so existing users can update. A documentation edit outside `plugin/` alone needs no bump.

2. Keep the marketplace source at `./plugin`. If you add or rename a skill, check the marketplace entry’s `skills` paths relative to that folder. Keep the skill names and installation commands stable. Document any path changes for users who link to a clone.
3. Leave platform versions in the skill text alone when bumping the plugin version. The two `SKILL.md` files have no release version field. The README has no version badge, and the repository has no changelog.
4. Merge the reviewed changes into `main`. The README install commands can pick up that commit before you publish a GitHub Release.

## Verify the candidate

Run these commands at the repository root. Use a clean checkout of `main` so validation covers the files you plan to tag.

```bash
git fetch origin main --tags
git status --short --branch
git rev-parse HEAD origin/main
git tag --list --sort=-version:refname
gh release list --repo ivan-magda/mobile-design-skills
claude plugin validate --strict .
claude plugin validate --profile directory --strict ./plugin
claude plugin tag --dry-run ./plugin
```

Check that both SHAs match, both manifests report the intended version, and Claude lists each skill once. Check the [remote tags](https://github.com/ivan-magda/mobile-design-skills/tags) and [GitHub Releases](https://github.com/ivan-magda/mobile-design-skills/releases) independently. If a tag exists, verify its commit and reuse it. Stop if it points elsewhere.

Test the README installation commands in a disposable project with an isolated Claude configuration. Check both skills together and each `--skill` selection. For packaging changes, upgrade an installation of the previous version and check `claude plugin details mobile-design-skills`. Confirm the version and both skill names. Check the paths and commit in `skills-lock.json` after `npx skills update -p`.

## Tag the reviewed commit

Use a numeric tag such as `1.0.2`, without a leading `v`. The first tag, `1.0.0`, was lightweight. For `1.0.1`, the maintainer signed an annotated tag with the message `Release 1.0.1`. Follow that precedent for new releases.

Use `claude plugin tag` only with `--dry-run` for this workflow. Its proposed `mobile-design-skills--vX.Y.Z` tag follows [Claude’s convention for plugin version ranges](https://code.claude.com/docs/en/plugins/publish). Keep the numeric tag for GitHub Releases. Consider a second, namespaced tag if another plugin needs version ranges.

The next commands create a local tag. Run them when ready to release, from the verified checkout. Use your configured signing key. Compare the printed tag target with the reviewed commit before pushing.

```bash
version=$(python3 -c 'import json; print(json.load(open("plugin/.claude-plugin/plugin.json"))["version"])')
sha=$(git rev-parse HEAD)
git tag -s -m "Release $version" "$version" "$sha"
git rev-parse "refs/tags/$version^{commit}"
```

Confirm the result equals `$sha`. Keep the same shell for the remaining steps. Push only that tag and check the remote commit on the line ending in `^{}`.

```bash
git push origin "refs/tags/$version"
git ls-remote --tags origin "refs/tags/$version" "refs/tags/$version^{}"
```

## Publish a GitHub Release

Prepare notes in a Markdown file outside the repository and set `notes` to its path. Cover user-visible changes since the last GitHub Release, including any intervening tags. Include migration steps and links to the relevant PRs. The [first release](https://github.com/ivan-magda/mobile-design-skills/releases/tag/1.0.0) used the tag as the title and had no custom attachments.

Create a draft for review. [The GitHub CLI flag `--verify-tag`](https://cli.github.com/manual/gh_release_create) prevents GitHub from creating a missing tag at a different commit.

```bash
gh release create "$version" --repo ivan-magda/mobile-design-skills \
  --verify-tag --title "$version" --notes-file "$notes" --draft
```

Check the draft, then publish it on GitHub when approved. For a stable release, check the latest release and its tag.

```bash
gh release view "$version" --repo ivan-magda/mobile-design-skills \
  --json tagName,name,isDraft,isPrerelease,url
gh api repos/ivan-magda/mobile-design-skills/releases/latest --jq .tag_name
```

## Claude Directory

Use `main` and plugin path `plugin` in the developer portal. Compare the validation SHA with the reviewed commit. Validation, submission and publication are separate steps. After the first submission, [Claude Directory follows the configured branch or tag](https://claude.com/docs/plugins/submit). If it tracks `main`, check the publication settings before merging future updates.
