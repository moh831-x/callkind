# CallKind

A browser-based prototype of an after-hours voice receptionist for local service businesses.

## Current implementation

The single-page demo walks through a **scripted** furnace-service callback request. It shows the caller and receptionist turns, speaks the receptionist turns with the browser's Web Speech API, and lets reviewers replay or reset the walkthrough.

**This version does not place or receive telephone calls, use an LLM, connect to Twilio, record speech, or store caller information.** The sample name and callback number are fictional. A Twilio Voice / ConversationRelay integration is planned, not implemented.

## Try the prototype

Open `index.html` in a modern browser and select **Start demo call**. Browser speech synthesis is optional; the transcript remains visible without audio. No account, credentials, microphone access, or real phone number is needed.

To run a local web server:

```sh
python3 -m http.server 8910
```

Then visit <http://127.0.0.1:8910>.

## Architecture

```text
Start demo call
       |
       v
JavaScript scripted conversation + timer
       |                       |
       v                       v
Visible transcript       Browser speechSynthesis
       |
       v
Replay / reset controls
```

All code runs in the browser. There is no backend, database, or live human-transfer integration. See [ARCHITECTURE.txt](ARCHITECTURE.txt) for the current implementation and intended Twilio design.

## Planned live integration

1. Receive an inbound call using a Twilio Programmable Voice number.
2. Connect the call to a backend through ConversationRelay.
3. Use an AI agent to answer approved business FAQs and collect a callback request.
4. Add explicit caller consent, tested escalation and human transfer, and secure callback storage.
5. Publish a working test number and verify a complete live call before claiming the hackathon's Twilio technology requirement is met.

## Technology

HTML, CSS, JavaScript, and browser speech synthesis. No build process or dependencies.

## License

MIT. See [LICENSE](LICENSE).
