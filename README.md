# Bilingual Notebook Hub

A personal, single-user command-line helper for bilingual ("Diglot Weave") English learning.

- Pushes the user's own bilingual study notes (Markdown) into the user's own Gemini Notebook.
- Reads and writes a small Google Sheet (`Bilingual-State-Hub`) owned by the user, which stores vocabulary review state and an inbox for notes.
- Runs locally on the user's computer. There is no server operated by the author.

This repository is the application homepage referenced by the Google OAuth consent screen of the author's own Google Cloud project. The tool is for private use by its author and a handful of the author's own Google accounts; it is not distributed as a public service.

## Google API scopes used

| Scope | Why it is needed |
| --- | --- |
| `https://www.googleapis.com/auth/notebook` | Create the monthly study notebook and add the user's notes as sources. |
| `https://www.googleapis.com/auth/spreadsheets` | Read and write the user's own `Bilingual-State-Hub` spreadsheet (vocabulary state and note inbox). |
| `https://www.googleapis.com/auth/cloud-platform` | Required by the Google Cloud CLI sign-in flow used to obtain the tokens above. |

See [PRIVACY.md](PRIVACY.md) for the privacy policy.

Contact: suliu0419@gmail.com
