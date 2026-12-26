# Study Plan Generator

A web app that uses Google's Gemini API to generate a personalized, day-by-day study plan from a student's subject, topic, available study time and perceived difficulty.

**[Live demo](https://study-plan-generator-i4yr.onrender.com/)**

## What it does

- Takes a subject and a specific topic to study
- Takes the number of days until the exam and the study hours per day
- Lets you choose a difficulty: easy, medium or hard
- Generates a study plan with the Gemini API and shows it in the app
- Saves the plan as a `.txt` file
- Moves between a landing page, input form, loading screen and results screen

## How it works

1. You enter your study information in the web page.
2. JavaScript sends the form values as JSON to Flask's `/submit` route.
3. Flask checks that all required fields are filled and converts days and hours to integers.
4. `generator.py` builds a prompt from your information and sends it to the Gemini API.
5. The plan is returned to the page and shown on the results screen.
6. You can download it as a text file.

## Error handling

- The page checks that the required fields are filled before submitting.
- The server checks for missing fields and invalid numbers.
- Failed requests are shown to the user.
- The page escapes the generated text before displaying it as HTML.

## Limitations

- The AI's plans are not independently checked for accuracy or suitability.
- The server checks that days and hours are integers, but does not enforce the ranges shown in the form.
- Difficulty options come from the page and are not checked again by the server.
- The app depends on the Gemini API being available.
- There are no automated tests yet.

## Run it locally

```bash
git clone https://github.com/TanviMukka/study-plan-generator.git
cd study-plan-generator
pip install -r requirements.txt
```

Create a `.env` file in the project root containing `GEMINI_API_KEY=your_api_key_here`. You will need a Gemini API key. Do not commit the file or share your key.

Then run `python app.py` and open `http://localhost:5000`.

## Project structure

```
study-plan-generator/
├── app.py                          # Flask application and /submit route
├── generator.py                    # Gemini API call and prompt
├── templates/
│   └── study-planner-mockup.html   # page and JavaScript
├── requirements.txt                # Python dependencies
└── README.md
```

## Built with

Python · Flask · Google Gemini API · HTML · CSS · JavaScript
