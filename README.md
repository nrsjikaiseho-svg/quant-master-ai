# QUANT MASTER AI — first functional PWA build

## Run locally
1. Extract the ZIP.
2. Serve the folder from a local HTTP server (service workers do not work from `file://`):
   - Python: `python -m http.server 8000`
   - Open `http://localhost:8000`
3. On Android Chrome, open the hosted app and choose **Install app** / **Add to Home screen**.

## AI setup
Open **AI & Settings**:
- Google Gemini: choose Gemini, keep `gemini-2.5-flash` or enter a model ID, add your API key.
- OpenAI: choose OpenAI API, enter a supported model ID and API key.
- Other compatible provider: choose custom endpoint and provide an OpenAI-compatible chat completions URL.

The browser sends requests directly to the selected provider. A key saved in browser local storage is not suitable for a public deployment. For production/multi-user use, add a backend proxy, authentication, rate limiting and secret management.

## Included in this build
- Responsive installable PWA shell and service-worker caching
- Question text input and screenshot upload to a vision-capable configured model
- Hindi/English UI language toggle and bilingual solution prompt
- Structured solution report: concept, formula, methods, oral approach, shortcut applicability, traps and final answer
- Local rule-based solver for selected patterns (successive equal percentage change and basic arithmetic)
- Practice starter bank, accuracy stats, weak-topic notebook and JSON export
- Gemini, OpenAI and OpenAI-compatible provider settings

## Current limitations
- This is a working first build, not a fully validated commercial maths engine.
- Broad question solving depends on the selected AI provider and model. AI can make mistakes.
- Local/offline solving is deliberately limited; it does not yet parse arbitrary handwritten maths or solve every SSC/Bank topic.
- Practice bank is a small starter set, not a PYQ database.
- Stats are local to this browser; there is no account sync or cloud backup.
- PWA installation and offline caching require HTTPS hosting (localhost is allowed for development).

## Recommended next engineering milestones
1. Add a backend API proxy and secure account-based key management.
2. Add deterministic symbolic/numeric verification for arithmetic, algebra, equations and word-problem calculations.
3. Build topic-wise verified SSC/Bank PYQ database with source/year metadata.
4. Add timed sectional mocks, spaced repetition scheduling and detailed analytics.
5. Add OCR correction UI before sending a screenshot to the model.
