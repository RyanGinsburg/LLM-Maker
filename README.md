# LLM Maker: fine-tune a chatbot on real chat history

LLM Maker is a Flask web app. You give it a Reddit username, a WhatsApp chat export, or a Discord export, and it turns one person's messages into a training set. It then fine-tunes an OpenAI chat model on that set and lets you chat with the result in the browser. It is for people who want a chatbot that writes like a specific person, without hand-writing JSONL or calling the fine-tuning API themselves. A person's messages on their own do not show what each one was replying to. So the app uses a second fine-tuned model to write a plausible message for each one to answer.

## The idea

A chat model is fine-tuned on pairs: a user message and the assistant's reply. Real chat history does not come in that shape. A Reddit history is only one person's posts and comments. A group chat mixes many speakers and does not say who is replying to whom.

LLM Maker treats each of the person's messages as the assistant's reply and asks a **helper model** to invent the line that came before it. The helper is a fine-tuned `gpt-3.5-turbo-1106` model. Its prompt asks it to write the previous line of the conversation in the same tone and style. Each training example has three parts: a system prompt that gives the bot its name, the generated line as the user turn, and the real message as the assistant turn ([app.py:192-247](app.py#L192-L247)). The repo does not include the data or code used to train the helper model.

## How it works

1. **Accounts:** users register and log in. Accounts live in SQLite ([ladder.db](ladder.db)), passwords are hashed with Werkzeug, and sessions use Flask-Session. A forgotten password can be reset through an emailed link that is valid for 5 minutes.
2. **Create an LLM:** the user names a new model. The app stores it in the `llm_data` table with the status "Name Created".
3. **Import data:** there are three sources. For Reddit, PRAW (the Python Reddit API Wrapper) fetches all of a user's posts and comments. For WhatsApp, upload the `.txt` chat export. For Discord, upload a folder of CSV files made with the [Discrub](https://chromewebstore.google.com/detail/discrub/plhdclenpaecffbcefjmpkkbdpkmhhbj?hl=en-US) Chrome extension. Uploaded files are saved under `storage/files/`.
4. **Parse and filter:** regular expressions split the chat into a set of messages for each speaker. Messages that contain links are dropped, and so are repeats within one upload. If a file has more than one speaker, a page lets you add each speaker to this LLM, add them to another LLM (new or existing), or discard them.
5. **Build the dataset:** for each message, the helper model writes the line before it. The examples are appended to `storage/jsonl/<name>_<id>.jsonl`.
6. **Fine-tune:** once the dataset has at least 10 lines, "Start Fine-tuning" uploads the file and starts an OpenAI fine-tuning job on `gpt-3.5-turbo-1106`. The job can be cancelled. Each time the home page loads, it checks the status of unfinished jobs.
7. **Chat:** when a job succeeds, a "Use" button opens a chat page that sends your messages to the fine-tuned model.

**Stack:** Python, Flask, Jinja templates with Bootstrap 5.1 (loaded from a CDN), SQLite, the OpenAI Python SDK, PRAW, Flask-Mail (Gmail SMTP), and itsdangerous for the reset tokens.

[llm_pipeline/](llm_pipeline/) is a separate script, older than the web app. It fine-tunes on one prepared JSONL file and then lets you chat with the model in the terminal or on a local web page.

## Repo layout

| Path | What it holds |
|---|---|
| [app.py](app.py) | The whole web app: config, data importers, dataset builder, fine-tuning, chat, and account routes |
| [ladder.db](ladder.db) | SQLite database with the `users` and `llm_data` tables |
| [templates/](templates/) | Jinja pages: [create.html](templates/create.html) (data log and fine-tune button), [texts.html](templates/texts.html) (drag-and-drop upload), [select_user.html](templates/select_user.html) (assign speakers), [chat.html](templates/chat.html), and the account pages |
| [static/styles.css](static/styles.css) | Styles for the web app |
| [llm_pipeline/llm.py](llm_pipeline/llm.py) | Standalone script: upload a dataset, fine-tune, then chat in the terminal or a local page |
| [llm_pipeline/datasets/samples/](llm_pipeline/datasets/samples/) | Three sample datasets with 10 examples each: Shakespeare-style rewriting, a caveman-voice chatbot, and product descriptions |
| [llm_pipeline/frontend/](llm_pipeline/frontend/) | Template and CSS for the standalone script's chat page |

## Quick start

Prerequisites: Python 3.9 or newer (the code uses `str.removesuffix`). You also need an **OpenAI API key with fine-tuning access (paid)**, **Reddit API credentials** for the Reddit importer, and a **Gmail address with an app password** for reset emails.

```bash
git clone https://github.com/RyanGinsburg/LLM-Maker.git
cd LLM-Maker
python3 -m venv .venv && source .venv/bin/activate
pip install flask flask-session flask-mail itsdangerous praw openai   # there is no requirements file yet
mkdir -p storage/files storage/jsonl   # the app expects these folders but does not create storage/files
```

Then edit [app.py](app.py):

- Lines 23-29: the Flask secret key, the Gmail address and app password, the OpenAI key, and the Reddit client ID, secret, and user agent.
- Line 36: `MAIL_DEFAULT_SENDER`. Set it to your own address.
- Line 227: the helper model ID. It points to a model on my OpenAI account. Replace it with a chat model your key can use, or the dataset step will fail.

```bash
python app.py   # starts the Flask debug server, by default at http://127.0.0.1:5000
```

To check that it works, open `http://127.0.0.1:5000/login` and register an account. There are no automated tests. Importing data and fine-tuning both cost money. The app makes one OpenAI chat completion for every imported message, and then runs the fine-tuning job.

To run the standalone script (paid, OpenAI key required):

```bash
cd llm_pipeline   # the script reads datasets/samples/ relative to this folder
# set api_key (line 10) and dataset_file_name (line 11) in llm.py first
python llm.py     # uploads the dataset, starts or reuses a fine-tuning job, checks it every 30 s, then asks: terminal (T) or local site (L)
```

## Status and limits

These parts work: accounts and password reset, the three importers, speaker assignment, building the dataset, starting and cancelling fine-tuning jobs, and chatting with a finished model. I found the issues below by reading the code. Where it says "confirmed", I also ran that function.

- **The helper model is tied to my account.** [app.py:227](app.py#L227) hard-codes a fine-tuned model that only my OpenAI account can call. Anyone else's dataset build will fail until they change it.
- **Single-speaker uploads end on an error page.** The dataset is written and the database is updated. Then the redirect calls `url_for('whatsapp')`, but the route's endpoint is named `w`, so Flask raises a `BuildError` ([app.py:789](app.py#L789)). Confirmed.
- **The Discord importer only reads part of an export.** `Discord_data` returns after the first folder it walks and starts over for each file. So it only reads CSVs that sit directly in the uploaded folder, and it keeps only the last file's messages. If the folder holds only subfolders, it raises `UnboundLocalError`. Confirmed.
- **The WhatsApp importer only reads one export format.** It parses lines like `[1/2/24, 3:04:05 PM] Name: message`, with the narrow no-break space WhatsApp puts before AM/PM. Other formats give no messages, and the extra lines of multi-line messages are dropped. Confirmed.
- **Chat:** each message goes to the model without the earlier turns. Chat history lives in memory and is lost on restart. The `/use` and `/exit` routes do not require a login.
- **Repeat uploads:** importing more data appends to the dataset file. Earlier messages are not checked for duplicates, because the code looks for a `message` key but the lines are stored under `messages`.
- **Base model:** the code fine-tunes `gpt-3.5-turbo-1106`. I have not checked whether OpenAI still offers it for fine-tuning.
- **Registration** only accepts Gmail, Yahoo, Outlook, Hotmail, and iCloud addresses.
- **No requirements file and no tests.**

Last smoke check (December 2026): on Python 3.14.8 with Flask 3.1.3, Flask-Session 0.8.0, Flask-Mail 0.10.0, openai 3.65.0, and praw 8.0.3, the app starts and serves `/login` and `/register`. The OpenAI, Reddit, and email steps were not run.

## References and credits

- [OpenAI fine-tuning guide](https://platform.openai.com/docs/guides/fine-tuning): the API used for uploads, fine-tuning jobs, and chat completions.
- [PRAW](https://praw.readthedocs.io/): the Python Reddit API Wrapper.
- [Flask](https://flask.palletsprojects.com/), [Flask-Session](https://flask-session.readthedocs.io/), and [Flask-Mail](https://flask-mail.readthedocs.io/).
- [Bootstrap 5.1.3](https://getbootstrap.com/), loaded from jsDelivr in [templates/layout.html](templates/layout.html).
- [Discrub](https://chromewebstore.google.com/detail/discrub/plhdclenpaecffbcefjmpkkbdpkmhhbj?hl=en-US), the third-party Chrome extension the app recommends for exporting Discord messages.
