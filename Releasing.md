# Releasing

Releases come from branch **`multicar`** and are made by the **Fork release** workflow.

## Steps

1. Make the change with a test, on `multicar` or a branch merged into it.
2. Set the new version in all four places, for example `2026.10.15`:
   - `FORK_VERSION`: this triggers the release;
   - `VERSION`: read by CMake;
   - `idf_component.yml`: `version:`;
   - `library.json`: `"version"`.
3. Add a section at the top of `.github/fork-release-notes.md`. Its first line is the release title: `## tesla-ble v2026.10.15: …`. Include a roll-back tag.
4. Update `ref:` in the README's usage example.
5. Push. Fork release builds and runs the tests on Mbed TLS 3.6 and 4. Only if they pass does it create the tag `v2026.10.15` and the GitHub release.

## Version numbers

- `YYYY.M.N`: year, month, and a release number that counts up. Not the day: there can be two releases on one day.
- Exactly three numbers, because the ESP-IDF component manifest allows nothing else.
- Never reuse or move a tag. Users pin them.

## When something is red

- **Fork release red** (tests failed): no tag is created, nothing reaches users. Fix, push, then start the release by hand: **Actions → Fork release → Run workflow → branch `multicar`**. A push alone won't release again, because `FORK_VERSION` didn't change. Don't use "Re-run" on the failed run: it reruns the old commit.
- **CI/CD Pipeline red, Fork release green:** the release is out and fine. Usually it's the **format check** (clang-format 21, 120 columns). Its log names the file and line. The fix is a normal commit, no new release.
- **Before touching the library's behaviour**, check how the component uses it: the component keeps the library "connected" across planned hand-overs to preserve sessions, and calls `set_connected(false)` only on a real link loss.

## After a release

Point the component at the new tag:
- `packages/board.yml`, `multicar-test.yml`, and the README's example and version table;
- then a component release, as described in the component's CHANGELOG.
