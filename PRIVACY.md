# Privacy Policy - Bilingual Notebook Hub

Last updated: 2026-12-11

Bilingual Notebook Hub ("the app") is a personal command-line tool run locally by its author on the author's own computer. This policy explains what data it accesses through Google APIs and how that data is handled.

## Data the app accesses

After the user signs in with a Google account, the app can access only:

- **Gemini Notebook** content in that account: it creates a notebook and adds the user's own study notes as sources (scope `notebook`).
- **One Google Sheet** named `Bilingual-State-Hub` that the user created: it reads and writes vocabulary review state and a note inbox (scope `spreadsheets`).
- Basic sign-in credentials needed to obtain access tokens (scope `cloud-platform`, used by the Google Cloud CLI sign-in flow).

## How the data is used

The data is used only to provide the app's own function: syncing the user's bilingual study notes and vocabulary progress between the user's local computer, Gemini Notebook and the user's spreadsheet.

## Storage and sharing

- OAuth refresh tokens are stored only on the user's own computer, in a private folder under the user's profile. They are never uploaded anywhere.
- The app has no backend server and the author does not receive, collect, store or have access to any user data.
- Data is not sold, shared with, or transferred to any third party, and is not used for advertising or for training AI models.
- The app's use of information received from Google APIs complies with the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Revoking access and deleting data

The user can revoke the app's access at any time at https://myaccount.google.com/permissions and can delete the stored tokens by removing the local folder `~/.config/nb-hub`. Notebooks and spreadsheets created by the app can be deleted directly in Gemini Notebook and Google Sheets.

## Contact

suliu0419@gmail.com
