# Study Plan Generator

Turns a subject, topic, days until the exam, hours per day and difficulty into a day-by-day study plan.

**[Live demo](https://study-plan-generator-i4yr.onrender.com/)**

## How it works

1. The page (`templates/study-planner-mockup.html`) sends the form to the `/submit` route as JSON.
2. `app.py` checks the input: all fields filled, days 1–60, hours 1–12 (whole numbers), and difficulty easy, medium or hard. These repeat the form's limits, since requests can skip the page.
3. `generator.py` builds a prompt and sends it to the Gemini API (`gemini-3.5-flash-lite`).
4. The plan comes back to the page, where it can be saved.

## Error handling

- Invalid input returns a message with status 400.
- A failed Gemini request is logged on the server and returns a general message with status 500.
- An empty AI response returns status 502.
- The page escapes the AI's text before displaying it.

## Limitations

- The AI's plan is not checked for accuracy or for fitting the time available.
- Tests cover the `/submit` route, not the page or the quality of the AI's plans.

## Run it locally

```bash
git clone https://github.com/TanviMukka/study-plan-generator.git
cd study-plan-generator
pip install -r requirements.txt
```

Create a `.env` file containing `GEMINI_API_KEY=your_key_here` (never commit it), then run `python app.py` and open `http://localhost:5000`.

## Tests

```bash
python -m unittest
```

The tests replace the Gemini call with a stand-in, so no API key is needed.

## Built with

Python · Flask · Gemini API · HTML · CSS · JavaScript
