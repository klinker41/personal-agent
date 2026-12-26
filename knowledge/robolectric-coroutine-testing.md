---
topic: robolectric-coroutine-testing
category: knowledge
tags: [knowledge, robolectric-coroutine-testing]
updated_at: 2026-12-26T07:02:25.973288+00:00
confidence: 0.95
---

# Knowledge: Robolectric-Coroutine-Testing

- When testing code that hops onto `Dispatchers.IO` before invoking a mocked
callback, `runCurrent()` alone only drains the test scheduler and causes flaky
verification failures; trigger a `CompletableDeferred<Unit>` from the mock
callback and wait with `awaitOnMain(timeoutMs)` instead.
- Flaky JUnit/Robolectric tests can be stress-tested with a temporary
`JUnitCore` repeat harness that asserts `result.wasSuccessful() &&
result.runCount == 1` across 100 iterations, then removed before committing.

- Use @Config(application = Application::class, sdk = [35]) on unit tests that
don't need custom Application initialization to prevent Robolectric from booting
the real Application class and hitting startup race conditions.
