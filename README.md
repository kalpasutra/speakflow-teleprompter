# SpeakFlow

An installable teleprompter for camera-facing speaking practice on mobile and desktop.

## Using SpeakFlow

Open [SpeakFlow](https://kalpasutra.github.io/speakflow-teleprompter/), paste a script, set the reading speed and text size, and select **Start practice**.

- Adjust speed while reading.
- Pause, resume or restart as needed.
- Hide the controls for a distraction-free reading screen. Tap the screen to reveal them.
- Install the app from a supporting browser to use it as a progressive web app.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| Space | Pause or resume |
| Up / Down | Increase or decrease speed |
| H | Hide or show controls |

## Privacy

Scripts and reading preferences are stored locally in the browser. They are not uploaded to a server, and no account is required. The app has no analytics or external dependencies.

## Development and deployment

This is a static HTML, CSS and JavaScript application. Serve the repository from localhost for local development. GitHub Pages deploys changes to the main branch through the included GitHub Actions workflow. The service worker provides offline support after the app has loaded successfully.
