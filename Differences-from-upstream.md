# Differences from upstream

Upstream ([yoziru/tesla-ble](https://github.com/yoziru/tesla-ble)) merged most of this library's original work in October 2026:
- the vehicle actions (#90);
- the crash fix (#94);
- the wake and session fix (#95);
- David Coulson's ESP32-C5 target and log level (#92, #93).

Upstream then moved to a new **v6 API**, with Python bindings for its Home Assistant integration. This library stays on the **v5 API** and takes upstream fixes **by hand**, one at a time, with tests.

## Kept here, not upstream

- **PSA crypto** (by David Coulson, upstream PR #91, still open). Mbed TLS 4 (ESP-IDF 6) removed the old crypto calls, and PSA builds on both 3.6 and 4.x. PSA's decrypt also always checks the reply's tag, so "decrypt but don't verify" can't happen. Stored keys keep their format.
- **Reply authenticity check** with the car's own counter. Upstream has an equivalent as #102. Here it comes with PSA.
- **Late replies logged at DEBUG**, not as warnings.
- **Tests against Mbed TLS 4**, in CI and before every release.
- **`pending_command_count()`**, also in upstream v6 with the same name and meaning.
- **Stricter session handling** (after upstream v6, rewritten for v5):
  - a session answer is trusted only within 4 s of its request, because it carries the car's clock;
  - an unanswered session request is renewed with a new id after that;
  - an answer echoing an older request's id is ignored;
  - a late fault or reply during a retry wait still belongs to its command;
  - a real disconnect drops replies that were decoded but not yet handled.

## Taken from upstream (ported)

- **#96:** a stuck session request completes its command once, with escalating limits and the retry delay actually applied.
- **#97:** send buffers sized for the largest message (they were 256 bytes on the stack).
- **#98:** the last request is kept per domain (security / infotainment).
- **#101:** **Regenerate key** drops the old sessions, and session info without a key no longer counts as authenticated.

## Not taken, on purpose

- **The v6 API and Python bindings.** A breaking rewrite, still without PSA. The ESPHome component would need rewriting for no gain on the ESP32.
- **Library-managed refresh after commands.** The component already refreshes after commands, tied into its turn-taking.
- **Per-request reply contexts (#112, full rewrite).** The important parts are covered by the session changes above. The rest would be a large rewrite of message handling, for problems our logs don't show.
- **Clean-ups #99, #100, #103.** They conflict with our code and change no behaviour.

## Keeping up

- Upstream changes are checked as they appear, against our code, and against how the ESPHome component uses the library: several cars taking turns on one radio.
- Each port gets its own test, and a release with notes and a roll-back tag.
- If upstream merges PSA (#91), the two would converge, and a proper rebase onto upstream becomes worthwhile.
