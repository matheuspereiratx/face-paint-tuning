# Threshold tuner for the wristband tent

Helps you pick a match threshold for the guests from your own photos instead of guessing.

- [Setup](#setup)
- [Questions](#questions)
- [Files](#files)

## Setup

1. Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`.
2. Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`).
3. Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
4. Plug in an arm64 phone and run the `app` configuration.
5. Select a folder's worth of photos named `person_1.jpg`, `person_2.jpg`... and read the table.

## Questions

### Can a band be reassigned?

Delete the old record and enrol again. The gallery has no edit-in-place for the face itself.

### What does equal-error mean?

The point where false accepts and false rejects are about equal. It is a neutral starting value, not a final answer.

### Does it need internet?

Not for the face check. Recognition and liveness run on the phone through the FaceOnLive SDK. Nothing in this project makes a network call.

### Is this production ready?

Still being filled in. The roadmap below is what I intend to do next.

## Files

- `(unit test) TunerMathTest.kt`
- `App.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Policy.kt`
- `Tuner.kt`
- `TunerMath.kt`
- `Ui.kt`

If a face check is only one step in your onboarding (ID scan, liveness, then match), the [idv-agent](https://github.com/faceonlive/idv-agent) repo chains those together on the server side.
