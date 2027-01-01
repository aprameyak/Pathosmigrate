# Privacy Policy

Pathos has no accounts and does not sell data. It captures screenshots of whatever tab you have it running on and sends them to a hosted backend for emotion analysis.

## What is captured and sent

While detection is running, the extension takes a screenshot of the visible tab every few seconds (`chrome.tabs.captureVisibleTab`) and sends it as a base64 image to the backend at `aprameyak-pathos.hf.space/analyze_screen`. This can include anything visible in that tab — faces on a video call, a photo, a video frame — not just your own face.

## What the backend does with it

- Decodes the image, runs face detection and emotion classification (DeepFace) on it, and returns the detected emotions and face positions.
- Keeps an in-memory cache of up to 100 recent results, keyed by a hash of the image data, so identical frames don't get re-analyzed. This cache lives only in server memory and is cleared on restart — it is not written to disk or a database.
- Does not otherwise store the image. Server logs record status messages (e.g. "Starting emotion analysis") but not the image content itself.

## What stays local

The emotion overlay drawn on the page, and the Start/Stop detection state, stay in the browser tab. The `storage` permission is declared in the manifest but the extension does not currently read or write anything to it.

## Permissions

| Permission | Why |
| --- | --- |
| `activeTab`, `scripting` | Draw the emotion overlay on the current tab |
| `tabs` | Capture a screenshot of the visible tab for analysis |
| `storage` | Declared, not currently used |

## Changes

Changes to this policy are recorded in the repository history.
