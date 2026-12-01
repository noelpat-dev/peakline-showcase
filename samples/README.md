# Selected source

These files come from the private Peakline repository, lightly trimmed where marked. They're here to show how the app is engineered: they won't build on their own, and they're not licensed for reuse (see [LICENSE](../LICENSE)).

| File | What it shows |
| --- | --- |
| [design/SummitToolbarButton.swift](design/SummitToolbarButton.swift) | A small design-system component. It swaps iOS 26's default glass toolbar buttons for the app's own hairline glyphs, and keeps the edge swipe-back working when the system back button is hidden. |
| [design/RestSunArtwork.swift](design/RestSunArtwork.swift) | The rest timer's "sun crossing the sky", driven by the clock rather than by animation state, so returning to the app never makes it jump. It respects Reduce Motion. |
| [workout/WorkoutRouteModel.swift](workout/WorkoutRouteModel.swift) | The pure value model behind "today's route": stops, progress, new bests and "start this one now" reordering. SwiftUI-free and fully unit-tested. |
| [workout/WorkoutRouteModelTests.swift](workout/WorkoutRouteModelTests.swift) | Its XCTest suite. |
| [coaching/ProgressionRules.swift](coaching/ProgressionRules.swift) | Deterministic progression rules behind the coach's next-target suggestions. |
| [backup-security/BackupSlotStorage.swift](backup-security/BackupSlotStorage.swift) | The two-slot encrypted backup store: paths, the pointer, the publish expectation, the upload fence, and the compare-and-swap publish that won't replace a backup the user didn't review. |
| [backup-security/firestore.rules](backup-security/firestore.rules) | The Firestore security rules that make that design hold on the server: owner-only access, verified email, a frozen-once-complete slot, a one-a-minute pointer limit, recent-sign-in deletion and tombstones. |
| [backup-security/backup.rules.test.excerpt.js](backup-security/backup.rules.test.excerpt.js) | An excerpt of the 122 emulator tests for those rules. |

## Source revisions

The file headers give the original paths in Peakline. Seven excerpts match revision `96bfdf8df49f0250a2836936379593396dac7864`. The backup slot excerpt includes source lines 1–517, and the emulator test excerpt includes lines 1–260. Each has a portfolio header and a trailing omission marker. The other five include the entire source file after the portfolio header.

The progression rules match the complete `GymTracker/Services/ProgressionRules.swift` at revision `15fe1be061bdc4b6b2bad55214755f0370fdf81c`, with a portfolio header.
