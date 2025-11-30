* Create Action to check code formating and tests on PRs.
* Add Co-Pilot as a reviewer to all PRs.
* Create an Action to deploy main to Pages on merge.
* Tests instantiate the service with new SudokuService() in beforeEach. Prefer DI so future deps (HttpClient, injected RNG, etc.) can be mocked and the tests remain accurate and maintainable.
* Tests rely on non-deterministic behavior from newGame() (random board generation). This can cause flakiness. Inject a RNG or stub board generation for deterministic tests.
* Animation provider deprecation: follow current guidance — either enable with importProvidersFrom(BrowserAnimationsModule) or disable with provideNoopAnimations() in src/app/app.config.ts.
* Verify provideZonelessChangeDetection() use is deliberate and documented for the team (zoneless CD has trade-offs).
* Prefer Angular testing utilities (TestBed/createInjector) with Vitest to mirror production injection patterns.
* Make newGame() testable by allowing injection of a deterministic generator or an optional seed.
* Replace assertions that depend on exact randomness with deterministic checks (e.g., board shape, no rule violations) or inject a stubbed generator in tests.
* Keep service methods small and pure where possible; move UI/state side-effects to components.
