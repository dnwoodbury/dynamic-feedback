# dynamic-feedback

A 16:9 digital-signage board that invites visitors to leave feedback and shows what people are saying. It has a dark, bold look, separate from the [eboards](https://github.com/dnwoodbury/eboards) and [library-hours](https://github.com/dnwoodbury/library-hours) boards.

## What it shows

- **Left:** a big prompt ("How was your visit?") and a QR code that opens your feedback form, plus the short link.
- **Right:** recent comments, one at a time, changing every 12 seconds, with star rating, first name (or "Library visitor") and how long ago.
- **Bottom right:** average rating, total responses (and how many came in this week), and a 5-to-1 star breakdown.

New responses are picked up every 2 minutes.

## Setup

### 1. Make the form

Create a Google Form with these questions. The exact wording can differ, as long as the words in the `COLUMNS` setting appear in the question.

| Question | Type | Matches setting |
| --- | --- | --- |
| How would you **rate** your visit? (1–5) | Linear scale 1–5 | `rating: "rate"` |
| Any **comment**s for us? | Paragraph | `comment: "comment"` |
| Your first **name** (optional) | Short answer | `name: "name"` |

In the form's **Responses** tab, click **Link to Sheets** to create the responses Sheet.

### 2. Add a "Show on board" column

In the responses Sheet, add a column to the right of the form's columns with the header **Show on board**. Type **yes** in a row to put that comment on the screen. Comments stay off the board until someone marks them, because this is a public display. Ratings from every response still count toward the stats.

To show every comment without review, set `REQUIRE_APPROVAL = false` in `index.html`.

### 3. Publish the Sheet as CSV

In the Sheet: **File → Share → Publish to web**. Choose the responses tab, choose **Comma-separated values (.csv)**, and click **Publish**. Copy the link.

Publishing makes the responses tab readable by anyone with that link, including names and comments that haven't been approved. If that's a concern, leave the name question out of the form.

### 4. Fill in the settings

At the top of the script in `index.html`:

```js
const FORM_URL = "https://forms.gle/...";        // the form's share link (used for the QR code)
const FORM_SHORT_URL = "go.ncsu.edu/feedback";   // optional: shorter text shown under the QR code
const RESPONSES_CSV_URL = "https://docs.google.com/spreadsheets/d/e/.../pub?output=csv";
```

You can also change `PROMPT`, `PROMPT_SUB`, `ROTATE_SECONDS` and the other settings there.

### 5. Turn on GitHub Pages

In this repo's **Settings → Pages**, set **Source** to **Deploy from a branch**, branch **main**, folder **/ (root)**. The board will be at `https://dnwoodbury.github.io/dynamic-feedback/`.

## Preview

Add `?sample=1` to the URL to see the board with made-up sample responses from `sample-feedback.csv`. A yellow **Sample Data** label shows whenever sample mode is on.
