# Package, out loud. (`voice-crm`)

A single-file, local-first browser app that turns spoken or typed service descriptions into structured, validated package fields and exports clean JSON—no backend, database, or API keys required.

![Package, out loud. interface](./1.png)

## Live Demo

Once GitHub Pages is enabled for this repository:
**https://saudstack.github.io/voice-crm/**

*(Note: Browsers require HTTPS for microphone access via the Web Speech API, so GitHub Pages is the easiest way to test voice input.)*

## What It Does

1. **Natural Voice or Text Capture:** Describe a service package in plain language using browser speech recognition (`SpeechRecognition` / `webkitSpeechRecognition`) or your device's keyboard microphone.
2. **Local Rule-Based Extraction:** Parses common details directly in the browser using JavaScript rules—no external AI APIs. Recognized fields include:
   - Package name, category (14 built-in categories), skill level, and target audience
   - Single vs. multi-session structure, session count, and 1-on-1 vs. group capacity
   - Delivery mode (Online, Offline, Hybrid) and visibility (Public, Private, All Access)
   - QAR pricing (detects per-session fees or calculates per-session pricing from a package total)
   - Booking dates anchored to Qatar time (`Asia/Qatar`), weekly weekday schedules or specific calendar dates, time slots, validity, and cancellation/rescheduling notice windows
3. **One-Field-at-a-Time Review:** Steps through conditional fields with a progress tracker, field-level voice dictation (*Speak this field*), tag management, optional image attachment (JPG/PNG up to 15 MB), and input validation.
4. **Clean Form JSON Export:** Downloads a structured `.json` payload containing only the verified form values—never the original raw dictation transcript.

## Privacy & Offline Use

- **Zero Backend:** Everything runs client-side in a single `index.html` file.
- **Standalone Download:** Click **Save app** in the top bar to save a self-contained local copy.
- **Local Error Logging:** Browser errors are saved only to `localStorage` and can be exported as a diagnostic JSON file without including dictated text or form values.
- **Speech Note:** Built-in browser speech recognition may use your browser vendor's speech service; keyboard dictation follows your device settings. This app itself does not transmit or store audio.

## Run Locally

No build step or dependencies needed:

```bash
git clone [https://github.com/saudstack/voice-crm.git](https://github.com/saudstack/voice-crm.git)
cd voice-crm
