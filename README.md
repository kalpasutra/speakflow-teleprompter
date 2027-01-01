# SpeakFlow

A private, installable teleprompter for camera-facing speaking practice on mobile and desktop.

Open [SpeakFlow](https://kalpasutra.github.io/speakflow-teleprompter/), paste a script and select **Start practice**.

- Eye-contact mode displays one short phrase in a fixed position near the camera; traditional smooth scrolling is also available.
- Adjust speed in words per minute (default 130), font size, reading width and height before or during practice.
- Pause, resume, restart, or drag the text to reposition it. Hide controls for a black, distraction-free screen; tap to reveal them.
- Install through a supporting browser for offline use.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| Space | Pause or resume |
| Up / Down | Increase or decrease speed |
| H | Hide or show controls |

## Privacy

Scripts and reading preferences are stored locally in the browser. They are not uploaded to a server, and no account is required. There are no analytics or external dependencies.

## Development and deployment

Serve the static files from localhost for local development. GitHub Pages deploys the main branch through the included GitHub Actions workflow. The service worker supports offline use and updates without interrupting an active practice session.
