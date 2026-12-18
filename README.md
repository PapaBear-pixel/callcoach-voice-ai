# CallCoach Voice AI

**Practice the call before it counts.**

CallCoach is a free browser voice AI practice agent. Talk or type through realistic scenarios, get coaching scores, and leave with a clear summary and next improvement — no account or API key required.

## Live demo

https://papabear-pixel.github.io/callcoach-voice-ai/

## Scenarios

- Book an appointment
- Handle a support issue
- Sales discovery
- Interview practice

## What it does

- Uses browser speech recognition where available, with typing as a fallback
- Speaks agent replies aloud with speech synthesis (toggleable)
- Asks scenario-specific follow-up questions
- Scores clarity, empathy, and specificity after every turn
- Produces a copyable call summary with one focused improvement
- Keeps conversation text in the browser tab

## Run locally

Open `index.html` in any modern browser. There is no build step and there are no dependencies. Microphone permission is optional.

## Tech

HTML, CSS, and vanilla JavaScript in a single file, using the Web Speech API. Hosted free with GitHub Pages.

## Roadmap

- Connect the same conversation engine to a phone channel
- Add more scenarios and difficulty levels
- Export summaries as files

## License

MIT
