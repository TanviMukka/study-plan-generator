# Study Plan Generator

Turns a subject, topic, days until the exam, hours per day and difficulty into a day-by-day study plan.

**[Live demo](https://study-plan-generator-i4yr.onrender.com/)**

## How it works

1. The page (`templates/study-planner-mockup.html`) sends the form to the `/submit` route as JSON.
2. `app.py` checks that every field is filled in and that days and hours are numbers.
3. `generator.py` builds a prompt and sends it to the Gemini API (`gemini-3.5-flash-lite`).
4. The plan comes back to the page, where it can be saved.

## Error handling

- Missing fields or non-numeric days and hours return a message with status 400.
- A failed Gemini request returns a message with status 500.

## Limitations

- The AI's plan is not checked for accuracy or for fitting the time available.
- The server does not reject zero or negative numbers.
- There are no automated tests yet.

## Run it locally

```bash
git clone https://github.com/TanviMukka/study-plan-generator.git
cd study-plan-generator
pip install -r requirements.txt
```

Create a `.env` file containing `GEMINI_API_KEY=your_key_here` (never commit it), then run `python app.py` and open `http://localhost:5000`.

## Built with

Python · Flask · Gemini API · HTML · CSS · JavaScript
