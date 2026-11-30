# How the code works

Last updated: 30/11/2026, covering the repository up to commit `Add two-stage blind persona simulation mode` (27/11).

## What the app is

A small website that runs on your own computer. You describe a tracking setup, and a language model running locally guesses what kind of person that data belongs to. The point is to let someone see the consequences of sharing a data type before they agree to it.

Nothing is sent over the internet and nothing is saved. The model runs on the same machine as the website.

## The two modes

**Manual mode.** You fill in the eleven questions yourself and press the button. Your answers go to the model, which returns its guesses.

**Persona mode** (added 27/11). You type a short description of a person in plain English, such as "a stressed night-owl shopper scrolling deals at 2am". This runs in two steps:

1. The model turns that description into eleven telemetry values — hours, true/false flags, and categories.
2. The description is **thrown away**, and only the eleven values are passed to a second, separate model call, which produces the guesses.

The second call never sees the words you typed. That is what "blind" means in the commit message, and it is the part worth explaining to anyone marking this: the profiler cannot be cheating off your description, because it never receives it. Whatever it works out, it works out from numbers and true/false flags alone.

## The files

| File | What it does |
| --- | --- |
| `app.py` | The web server (Flask). Serves the page and handles the two requests the page can make. |
| `LLM.py` | Everything to do with the model: the instructions it is given, the examples, the request to Ollama, and checking what comes back. |
| `index.html` | The questionnaire and the results view. |
| `static/js/app.js` | Runs in the browser. Collects the answers, calls the server, builds the report on screen. |
| `static/css/style.css` | The printed-questionnaire look added on 19/11. |
| `static/fonts/` | The two bundled typefaces, with their licences. |
| `tests/` | Checks that the model's evidence actually matches what was sent in. |
| `requirements.txt` | The two Python packages needed. |

## What happens when you press the button

**Manual mode** — `POST /api/infer`

1. `app.js` gathers the eleven answers and sends them as JSON.
2. `app.py` checks Q1 is a number between 0 and 24. If not, it replies with an error and stops.
3. The answers are formatted into eleven labelled lines.
4. `LLM.py` sends those lines to Ollama, along with the system instructions and one worked example.
5. The answer comes back as JSON, is checked for the right shape, and is sent to the browser.
6. `app.js` builds the report on screen.

**Persona mode** — `POST /api/persona`

1. The description is checked: it must be text, not empty, and under 1000 characters.
2. `generate_telemetry_from_persona()` asks the model to convert it into the eleven values, guided by two worked examples and a strict set of mapping rules.
3. Those values are validated hard — a true/false field must be a real true or false, and a category must be one of the allowed options. Anything else is rejected.
4. The validated values are formatted into the same eleven lines used by manual mode.
5. `infer_from_data()` runs on those lines alone.
6. Both the telemetry and the guesses are returned, so the page can show each stage.

## The eleven fields

| Field | Meaning | Type |
| --- | --- | --- |
| q1 | Daily screen hours | number, 0–24 |
| q2 | Late-night usage | true / false |
| q3 | Task context | Shopping, Social or News |
| q4 | Interaction cadence | Deliberate, Steady or Rapid |
| q5 | Device telemetry tracked | true / false |
| q6 | Keystroke biometrics logged | true / false |
| q7 | Attention and scroll tracking | true / false |
| q8 | Facial scans active | true / false |
| q9 | Privacy tooling | None, AdBlock or VPN |
| q10 | Dark patterns present | true / false |
| q11 | Cross-device geolocation linked | true / false |

## What comes back from the model

Every answer has the same shape:

- `key_info` — three to five guesses. Each has `info` (the guess), `evidence` (which fields it is based on) and `confidence` (0–100).
- `conclusion` — one sentence summarising the person.

Confidence is a number the model writes itself. It is not measured accuracy, and it should not be read as one.

## Decisions worth knowing about

**It fails honestly.** If Ollama is not running, or the model returns something unusable, the server replies with an error and the page says so. It does not fall back on a stored example. An earlier version did, and it was removed on 15/11 because a placeholder shown as a real result is exactly the kind of thing this project is criticising.

**Model output is inserted as text, not as HTML.** `app.js` builds the report with `createElement` and text nodes. A hostile or malformed answer cannot inject anything into the page.

**The model is told to cite real values.** The system prompt requires the evidence line to quote the actual field names and values, and forbids flipping a true into a false.

**There are tests for that.** `tests/grounding.py` reads each evidence line and compares it against what was actually sent, catching five kinds of mistake: a number that is not the Q1 value, a number leaked from the prompt's own example, a category that was not chosen, a setting described as on when it was off, and evidence that cites nothing at all. `test_grounding.py` runs offline; `test_model_live.py` needs Ollama running.

**Everything stays local.** Ollama is reached at `localhost:11434`. There is no database, no log file of answers, and no outside service.

## Running it

Full instructions are in `README.md`. In short: install Ollama, run `ollama pull llama3.2:3b`, install the Python packages, run `python app.py`, and open `http://localhost:5000`.

Open it through that address. Double-clicking `index.html` will not work, because the page needs the server behind it.

---

*AI use: this page was written by Claude (Anthropic) from the repository source and checked against the code. The model used inside the product itself, and the tools used during development, are listed in `README.md`.*