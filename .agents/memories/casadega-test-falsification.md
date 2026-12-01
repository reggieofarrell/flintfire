# Test falsification and assertion strength

- For every new or materially strengthened behavioral test, use a negative control. Run the focused
  test against the original bug, or temporarily break the smallest piece of behavior the test
  protects. Confirm it fails for the expected reason, restore the correct code, and verify that the
  focused test passes.
- One intentional break can cover several assertions that protect the same behavior. When several
  tests claim to catch that defect, verify that each fails for the expected reason. Use separate
  breaks for independent behaviors.
- If the test passes while the behavior is broken, strengthen the test and repeat the check. Report
  any negative control that could not be run and leave the claim unverified.
- Prefer exact public values and structural assertions. A partial or negated substring match can
  miss truncation, corruption, or partial disclosure. Hold unrelated inputs constant so only the
  behavior under test can explain the result.
- Keep mutations local and reversible. Preserve unrelated work and avoid production data, remote
  services, credentials, shared infrastructure, and committed history.
- Record the intentional break and the focused command in the existing verification summary. This is
  part of the test evidence and needs no separate report.
