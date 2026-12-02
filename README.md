# dynamic-feedback

A 16:9 digital-signage board for quick polls. A QR code invites people to vote in a Google Form, and the board shows live results from the form's responses Sheet. It has a dark, bold look, separate from the [eboards](https://github.com/dnwoodbury/eboards) and [library-hours](https://github.com/dnwoodbury/library-hours) boards.

**Current poll:** What do you want to eat for lunch at the retreat? (Neomonde, Chipotle, A Place at the Table, Village Deli, Olive Garden, Other)

## What it shows

- **Left:** the poll question and a large QR code that opens the form.
- **Right:** a live bar for each choice with vote count and percentage, sorted by votes, with the leader highlighted in red. Typed-in "Other" answers are listed under the Other bar.
- **Bottom right:** total votes, which choice is in the lead (or a tie), and how long ago the latest vote came in.

New votes show up within 30 seconds.

## Privacy

The board only downloads the **Timestamp** and **answer** columns from the Sheet. Other columns are never loaded: for the lunch poll, that's the email address (column B) and the "Other feedback about lunch?" answers (column D), which never appear on screen. Typed-in "Other" answers are counted under **Other** and listed under its bar as they come in (repeats are grouped, like "Thai ×2"). Other is always shown last and can't be "Leading", since it mixes different answers. Because those answers are free text and appear on screen as typed, set `SHOW_OTHER_ANSWERS = false` in `index.html` if the board is somewhere public.

The Sheet does need to be shared as **Anyone with the link can view**, which means anyone who has the Sheet's link can see every column, including emails. To avoid that, turn off email collection in the form's settings, or keep the Sheet link private.

## Running a new poll

1. Make a Google Form with one **multiple choice** question. Turn on **Link to Sheets** in the Responses tab.
2. In the responses Sheet, click **Share** and set **General access** to **Anyone with the link → Viewer**.
3. Edit the settings at the top of the script in `index.html`:

```js
const EYEBROW = "Lunch retreat poll";               // small red label
const EYEBROW_ICON = "fa-utensils";                 // Font Awesome icon
const PROMPT = "What do you want to eat for lunch?";
const PROMPT_SUB = "Scan to vote for lunch. It only takes a few seconds.";
const FORM_URL = "https://docs.google.com/forms/d/e/.../viewform";   // QR code goes here
const SHEET_ID = "...";            // from the Sheet link: /spreadsheets/d/THIS_PART/edit
const TIMESTAMP_COLUMN = "A";      // Sheet column with the timestamp
const ANSWER_COLUMN = "C";         // Sheet column with the answer
const CHOICES = ["Neomonde", "Chipotle", "A Place at the Table", "Village Deli", "Olive Garden"];
```

`CHOICES` must match the form's options exactly (capitalization doesn't matter). Anything else is counted as `OTHER_LABEL`. Set `OTHER_LABEL = ""` if the form has no Other option.

## Hosting

In this repo's **Settings → Pages**, set **Source** to **Deploy from a branch**, branch **main**, folder **/ (root)**. The board will be at `https://dnwoodbury.github.io/dynamic-feedback/`.

## Preview

Add `?sample=1` to the URL to see the board with made-up votes from `sample-poll.csv`. A yellow **Sample Data** label shows whenever sample mode is on.
