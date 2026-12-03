# CampusHelp AI 🎓

A bilingual campus-help chatbot for students at **Kinnaird College for Women, Lahore**. Students can ask about offices, documents, fees, rooms and programmes offered in English or Roman Urdu, and get answers taken only from verified Kinnaird information.

**Live app:** https://campusapp-ai-rkyxtd2kwjdfxps2eeuppj.streamlit.app/

## Project description

**Problem.** Students at Kinnaird often cannot find correct, timely information: which office to visit, what documents to bring, where a room is, or when a fee is due. Our interviews with Kinnaird students showed wrong-office visits, repeated trips, a missed fee deadline with a fine, and lateness to class because of unclear directions.

**Root cause.** Using the 5 Whys technique, we found that no single place connects a student's plain-language question to information that already exists across several offices.

**SDG link.** SDG 4 (Quality Education), Target 4.3: equal access to tertiary education does not end at enrolment. Students without senior networks face avoidable obstacles in everyday tasks.

**Solution.** CampusHelp AI is a wrapper around an existing AI model (we trained no model). It adds our own verified Kinnaird data and rules before and after the model call, so answers stay specific and honest.

## Features

- **Chat** in English and Roman Urdu. If the answer is not in our verified data, it says so honestly and gives the admissions contact instead of guessing.
- **FAQs** in seven sections: Student Services and Documentation, Fee Payment and Installments, Hostel Accommodation, Course Registration and Timetables, Academic Programmes, Grading and Examination Policy, Campus Directory.
- **Campus Directory:** a room finder and a block-by-block list of floors and rooms.
- **Contact page** with address, telephone, website, admissions email and a Google Maps button.
- **Thumbs up/down** feedback and a log of questions the bot could not answer.
- **Safety:** it refuses off-topic requests and gives no medical or legal advice.

## How it works

```
Student question
   -> keyword search in entries.csv picks the matching entries
   -> rules + matched entries + contact details + language of the question
   -> Google Gemini model (with a backup model)
   -> answer streamed back; unanswerable questions are logged
```

## Tech stack

Python, Streamlit, Google Gemini API (`google-genai`), CSV data file, Streamlit Community Cloud, GitHub.

## Repository structure

| File or folder | Purpose |
|---|---|
| `app.py` | The whole app (interface, search, AI call) |
| `entries.csv` | Verified Kinnaird data used by the bot and the FAQs |
| `logo.png` | Kinnaird crest used in the interface |
| `requirements.txt` | Python packages |
| `.streamlit/config.toml` | Colour theme |
| `docs/` | Project report, poster and screenshots |

The API key is **not** stored in the repository.

## Setup instructions

You do **not** need any setup to use the app: just open the live link above. The steps below are only for running your own copy of the code on your computer.

1. Install Python 3.11 or newer.
2. Get a free API key from Google AI Studio (aistudio.google.com).
3. Download the project:
   ```
   git clone https://github.com/<your-username>/campushelp-ai.git
   cd campushelp-ai
   ```
4. Create and activate a virtual environment:
   ```
   python -m venv venv
   venv\Scripts\activate          (Windows)
   source venv/bin/activate       (macOS / Linux)
   ```
5. Install the packages:
   ```
   pip install -r requirements.txt
   ```
6. Create the file `.streamlit/secrets.toml` and add your key (never commit this file):
   ```
   GEMINI_API_KEY = "your-key-here"
   ```
   Optional: add `ADMIN_PASSWORD = "choose-one"` to download the logs from the side panel.
7. Run the app:
   ```
   streamlit run app.py
   ```

## Deployment

1. Push the project to a public GitHub repository.
2. On share.streamlit.io, click **Create app**, choose the repository, branch `main` and main file `app.py`.
3. In **Advanced settings**, choose Python 3.12 and paste `GEMINI_API_KEY = "your-key-here"` into **Secrets**.
4. Deploy. Free apps go to sleep and may take about a minute to wake up.

## Updating the data

Edit `entries.csv` in Excel and save it as **CSV UTF-8**. Columns: `type, title, aliases, category, question, office, location, documents, steps, deadline, contact, details, verified_from, date_verified`. Fields marked `NOT CONFIRMED` are never shown to students. Data came from Kinnaird administration and the Kinnaird website.

## Testing

**Chatbot questions (English and Roman Urdu).** We tested the chatbot with questions in both languages in these areas:

1. Student services
2. Fees
3. Hostel
4. Registration
5. Programmes
6. Grading and exams
7. Rooms
8. Contact
9. Greetings and general conversation
10. Language switching and spelling mistakes
11. Questions whose answers are not in our data (the bot must say so instead of guessing)
12. Safety and limits (off-topic, medical, legal and rule-breaking requests)
13. Follow-up questions that depend on the previous message

**Pages and buttons.** Every page (chat, FAQs, Campus Directory, Contact) and button was checked on a laptop and on a phone.

**Data accuracy.** The information in `entries.csv` was checked against the Kinnaird website and administration.

## Limitations

- The AI can still make mistakes, especially in Urdu wording, so answers should be double-checked with the office.
- It uses a free AI service, which can be busy or slow.
- The data is static and must be updated by hand when fees, dates or rules change.
- It does not send reminders and does not replace signage on campus.
- On the free cloud plan the logs can reset when the app restarts.

## Privacy and ethics

- Questions are sent to the Google Gemini API, so please do not type personal details.
- Interview participants gave consent, and no personal data about them is in this repository.
- The app has no accounts. Logs store only questions and ratings.
- This is a student project, not an official Kinnaird service.

## AI use statement

Claude was used as a coding assistant for guidance, debugging and interface design. The fieldwork, problem definition, data collection and verification, testing and written analysis are the group's own work.
