# SayIt Assistant

A Java desktop assistant that answers spoken questions. Press record, ask a question out loud, and SayIt transcribes it with OpenAI Whisper, answers it with GPT, and keeps a per-user history of questions and answers. It also understands voice commands such as deleting a question, clearing the history and setting up or sending email.

Built by a 5-person team in UC San Diego's CSE 110 (Software Engineering), Spring 2023. This repository is a portfolio copy of the team's repository with credentials removed; the full commit history and authorship are preserved.

## Architecture

| Part | What it does |
|---|---|
| **Client** (`src/client`) | Java Swing UI: login and sign-up, recording, question history sidebar, email setup |
| **Server** (`src/server`) | Java `HttpServer` with a thread pool; `/auth` for accounts and tokens, `/api` for questions; calls Whisper, GPT and JavaMail |
| **Database** | MongoDB: user accounts, settings and question history |
| **Mocks** (`src/mock`) | Mock Whisper, GPT, database, mail and HTTP exchange so the test suite runs without network access |

**Tech stack:** Java, Java Swing, Java HTTP Server, MongoDB, JavaMail, OpenAI Whisper and GPT APIs, JUnit 5, Checkstyle, Make

## My contributions (Geon Kang)

- Worked on the Java HTTP server: token authentication and a thread pool for handling concurrent requests
- Reviewed and merged teammates' pull requests, including the delete-question and clear-all features

## Running locally

Requires a JDK and Make. Set your own credentials in the `ENV` line of the `Makefile`:

```
MONGO_URI="mongodb+srv://<user>:<password>@<cluster>/..."   OPENAI_TOKEN="<your OpenAI API key>"
```

Then:

```
make            # compile
make server     # start the backend
make client     # start the desktop client (in another terminal)
make test       # run the JUnit test suite with mocks
make check      # Checkstyle linting
```

## Team

Andrew Russell · Tyler Lee · Adhithya Ananthan · Pranav Nair · Geon Kang
