# FowlBrowser

Follow the tab ownership and lifetime rules in `SPEC.md` and the behavior of the branch under test.
Check that one session cannot act on another session’s tab. Exercise cleanup after disconnect
as well as normal completion. Keep personal profiles out of automated scenarios.

Use the focused Node tests listed in `README.md`. For browser behavior, reproduce in a test
profile with the end-to-end harness in `test/run.mjs`. Identify which browsers were exercised.
