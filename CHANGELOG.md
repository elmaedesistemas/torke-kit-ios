# Changelog

## 0.5.0 · 2026-12-12

What the screen shows live is what gets saved. Same results as TorkeKit for Android 0.5.0.

- Live marks from the official analysis: while running, `RunSession` runs `RunAnalyzer` on what has
  been recorded every 0.25 s, so `passed` events and `snapshot.distance` match the final result
  (same launch, same rollout, accelerometer and GPS together). Before, they came from the GPS alone
  and could be more than a second off at 60 feet. The distance falls back to the GPS until the
  analysis finds the launch.
- `RunSnapshot.endReason` (`RunEndReason`: `distance`, `backedOff`, `timeLimit`): why a standing
  start ended by itself.
- `RunQuality.Issue.notALaunch`, a serious issue: 60 ft over 3.5 s, 1/8 over 16 s or 1/4 over 25 s
  (`Limits.maxSixtyFeet`, `maxEighthMile`, `maxQuarterMile`). Creeping in traffic or pushing the car
  is not a launch and should stay out of best times.

## 0.4.0 · 2026-11-22

Track tools: Christmas tree, lap timer and geofences, phone-only. Same results as TorkeKit for Android
0.4.0, checked with shared fixtures (`circuit.torkerun.json`, `phase4-expected.json`).

- `ChristmasTree` (`.pro`, `.sportsman`): the lights on the samples' clock, `lit(at:)`, a seeded
  random auto-start, and `RunResult.reaction(on:)`, `leftStageAt` and `package(on:)`.
- `LapTimer` with `TimingLine`s: laps, sectors, `delta` against the best lap and `predictedLap`.
- `Geofence` (circle or polygon, JSON), `TorkeRun.check(_:)` (`GeofenceCheck`), `first(containing:)`
  and `Geo` (haversine distance, local projection).

## 0.3.0 · 2026-11-22

Validation against timeslips and the most from the phone's GPS. Same results as TorkeKit for Android 0.3.0,
checked with shared fixtures (`validation.json`, `validation-expected.json`).

- `torke-validate`: `Timeslip`, `RunComparison`, `ValidationReport` (bias, mean absolute error, RMS and
  worst case per mark, against `ValidationTargets`), `TorkeRun.compare(with:)` and the `torke.validation`
  JSON (`ValidationSet`). The `torke-validate` executable: `swift run torke-validate --help`.
- `DragDistance.threeThirtyFeet` (330 ft).
- `RunSnapshot.gpsRate`: GPS fixes per second over the last 5 s.
- `TorkeKitSensors`: `PhoneBarometer` for the station pressure.

## 0.2.0 · 2026-11-21

More measurements, run quality and suspension geometry. Same results as TorkeKit for Android 0.2.0,
checked with shared fixtures.

- Marks: `elapsed(toDistance:)`, `speedKmh(atDistance:)`, `time(toKmh:)`, `time(fromKmh:toKmh:)`,
  `zeroTo60mph`, `thousandFeet`, `halfMile`. `RunAnalyzer.analyze(…, stopDistance:)` reads past the 1/4.
- `RunResult.launchG` and `peakG`.
- Rolling and braking: `IntervalAnalyzer`, `IntervalResult`, `RunSession.arm(mode:)` with `.rolling`
  and `.braking`, the `.intervalFinished` event and `RunFailure.noInterval`.
  `AxisCalibration.forwardAccel(_:orientedBy:)` checks "forward" against the GPS.
- `Weather`: air density, density altitude, SAE J1349 correction; `RunResult.corrected(for:)`.
- `PowerEstimate`: Hale from trap speed and from ET, wheel power along the run.
- `RunQuality`: GPS rate, accuracy and dropouts, slope from GPS altitude, loose mount, phone moving,
  sensors against GPS; graded good, fair or poor.
- Suspension: `SuspensionSetup` (4-link, ladder bar, torque arm), `SuspensionGeometry` (instant center,
  anti-squat, bar angles, warnings), `TargetWindow`, `FourLinkHoles` and `SetupChange`.
- `GPSSample.altitude`; `TorkeRun.interval`, `weather` and `suspension`. Optional fields: format version 1.
- `PhoneSensorProvider` sends the GPS altitude.

## 0.1.0 · 2026-11-21

First open release, the same as TorkeKit for Android 0.1.0.

- Engine: `AxisCalibration`, `SpeedFilter`, `RunAnalyzer`, `DemoRun`.
- `RunSession` with `RunSnapshot`, `RunEvent` and `RunSessionOptions`.
- Launch detection catches a launch that ramps up over a few tenths of a second; a bump while
  armed no longer disarms, rolling or creeping does.
- `torke.run` JSON (`TorkeRun`) with the reference fixture `Fixtures/demo-42.torkerun.json`.
- `RunDataProvider`, `RecordedRunProvider` and `SensorSample`.
- `TorkeKitSensors`: `PhoneSensorProvider` for iOS.
