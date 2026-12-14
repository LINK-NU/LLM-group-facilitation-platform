# Hidden-Profile Group Decision-Making Experiment

Web application used to run the online experiment reported in the paper. Groups of three
participants act as a faculty search committee and choose among three candidates. The
candidate information is distributed as a *hidden profile*: some attributes are shared by
all members and others are visible only to individual members.

Each group is assigned to one of three conditions (`Condition` in `models.py`, loaded from
`initial_database.json`):

| id | Condition |
|----|-----------|
| 0  | Control: no LLM |
| 1  | Individual-level LLM: each member has a private assistant |
| 2  | Group-level LLM: a shared assistant takes part in the group chat  |

## Repository structure

```
django_server/                 Backend (Django + Channels, Python 3.11)
  group/                       Project settings, ASGI/WSGI, URLs
  hidden_profile/
    models.py                  Data model (participants, groups, messages, surveys, candidates)
    views.py                   REST API (participant creation, matching, votes, surveys, bonus)
    consumers.py               WebSocket consumer for the group chat and LLM interventions
    gpt.py                     OpenAI client and prompt construction
    *.txt                      LLM system prompts (see below)
    management/commands/       create_candidates (candidate profiles), createsu (admin user)
  initial_database.json        Fixture with the experimental conditions
vue-project/                   Frontend (Vue 3 + Vite)
  src/router/index.js          Participant flow (consent, pre-survey, instructions, task, post-surveys)
  src/views/                   One view per step of the flow
survey.md                      Survey items (NASA-TLX, discussion quality, ...)
```


## Running locally

Requirements: Python 3.11, Node 20+, PostgreSQL, Redis, and an OpenAI API key.

```bash
# Backend
cd django_server
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env              # then fill in the values
python manage.py migrate
python manage.py loaddata initial_database.json
python manage.py create_candidates
python manage.py runserver        # daphne serves HTTP + WebSockets on :8000

# Frontend (in another terminal)
cd vue-project
npm install
npm run dev
```

With `VITE_TEST_MODE=true` (the default in `.env.development`), the entrance page lets you
enter a test ID and pick a condition by hand instead of reading Prolific URL parameters.

The `.ebextensions/`, `.platform/` and `Procfile` files contain the AWS Elastic Beanstalk
configuration used for the deployment. They are not needed to run the app locally.

