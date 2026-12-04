# Tagging guide

This guide explains each column in `data/books.csv` and `data/theme_journeys.csv`. It is for anyone adding or checking a book or a journey.

The catalog exists so we can suggest a reader's next book based on where they are emotionally, and not only on books like the one they just read. From any book, the next one can:

- **stay** on the same ground
- **deepen** into it
- **move forward** to the next step
- **contrast** with a change of subject

The four moves are defined in [Theme journeys](#theme-journeys) below.

Most of the fields below exist to make these moves possible.

## General rules

- One row per book
- If a field holds several values, separate them with semicolons (`;`), for example `loneliness;friendship;mental health`
- Keep tags short and lowercase, except for names (places, people, events)
- Use an existing tag before inventing a new one, e.g., use `loneliness` everywhere, never `loneliness` in one row and `being alone` in another
- If you're not sure about a tag, still fill it in, then mark it in `confidence` and `confidence_notes`

## Fields

### id
A short, unique name for the book, in lowercase with hyphens, such as `the-book-thief`. It never changes, even if the title is corrected later.

### title
The title as published in English.

### author
The author's name as it appears on the cover. For a translated book, use the original author, not the translator.

### year
The year the book was first published, in any language. If the English edition came later, put that year in `confidence_notes`.

### genre
One short label for the kind of book, such as `contemporary fiction`, `historical fiction`, `memoir`, `classic novella` or `business history`.

### fiction_or_nonfiction
Either `fiction` or `nonfiction`.

### themes
3 to 5 subjects the book is really about. These are what it explores, not its plot. Use only themes from [`docs/theme-vocabulary.md`](theme-vocabulary.md). Examples: `loneliness`, `belonging`, `resilience`, `family`, `moral courage`.

### tone
How the book feels to read. Use 2 to 4 words, such as `warm`, `heavy`, `funny`, `hopeful`, `lyrical`, `ironic`, or `bittersweet`. A book can be both `heavy` and `hopeful`.

Any book with dark, violent or bleak content must include `heavy` or `dark`, even if it is fast, funny or satirical. A light tone must never hide a hard book.

### book_attributes
What the book can give a reader right now. Choose one or more of these six:

| Need | Pick it when the book… |
|---|---|
| `comfort` | feels safe and kind, and leaves you feeling better |
| `escape` | takes you somewhere else entirely |
| `perspective` | helps you see your life, or other people's, differently |
| `meaning` | helps you make sense of loss, pain or big questions |
| `inspiration` | makes you want to act, build or change something |
| `laughter` | makes you laugh out loud |

Keep to this list so that books can be matched on it.

### leads_from
What a reader might be going through when this book is the right one to pick up, written as short situations. Examples: `feeling isolated or invisible`, `grieving a loss`, `restless in your career`.

This is the most important field for matching a reader to a book.

### leads_to
Themes a reader might be ready for after finishing this book, using only themes from [`docs/theme-vocabulary.md`](theme-vocabulary.md). These are what connect one book to the next. For more possible next steps, `data/theme_journeys.csv` links each theme to others. A `leads_to` tag that matches another book's `themes` means that book is a possible next read.

### pace
How quickly the book moves:
- `slow`: reflective, with dense prose or a lot of interior thought
- `steady`: moves along at an even pace
- `fast`: hard to put down

### length
- `short`: under about 250 pages
- `medium`: about 250 to 450 pages
- `long`: over about 450 pages

Page counts vary between editions, so treat these as rough guides.

### content_notes
Heavy topics a reader may want to be warned about before starting, such as `suicide`, `childhood abuse`, `racism and racial slurs` or `war violence`. Name the topic plainly, without spoilers where possible. Leave it empty only if there is truly nothing to flag.

### confidence
Either `high` or `low`:
- `high`: every tag in the row is well known or has been checked
- `low`: at least one tag is a guess. Name it in `confidence_notes`

### confidence_notes
Free text. Say which tags are uncertain and why. Also use it for anything a later reviewer should know, such as a translation date or a corrected title.

### source
Who chose the book. Use exactly one of:
- `my pick`: chosen by the project owner
- `interviewee`: suggested by someone interviewed or surveyed for the project
- `AI suggested`: proposed by an AI assistant and then approved

## Theme journeys

`data/theme_journeys.csv` links one theme to another. Each row has:

- `from_theme` and `to_theme`: two themes from the vocabulary.
- `move_type`: one of the four moves below.
- `ready_when`: optional. A short sign that a reader is ready for this move, written as something the reader feels or says, such as `feels boxed in by expectations`. Leave it empty if the move suits anyone.
- `why`: one plain sentence explaining the link.

The four moves:

- **stay:** the next book is on the same emotional ground, through a closely related theme. Stay rows work in both directions. List each pair once.
- **deepen:** the next book goes further into the same territory, often harder or more complex.
- **move forward:** the next book is the natural next step once the reader is ready. Use `ready_when` to say what "ready" looks like.
- **contrast:** the next book changes the subject on purpose, to give relief or a fresh view. Keep a contrast row only when the change of subject is the point; a change in how a book feels is handled by tone.

A theme can always lead to itself as a stay, so those rows are not listed.

## Checking a row

Before adding a row, check:

1. Does it have 3 to 5 themes, all from the theme vocabulary? Are its `leads_to` themes from the vocabulary too?
2. Do its needs come only from the six listed above?
3. Are `leads_from` entries written as situations a reader is in, and not as themes?
4. Have you listed the content notes?
5. If you guessed anything, does `confidence_notes` say so?
6. Is `source` one of `my pick`, `interviewee` or `AI suggested`?
7. If the book has dark, violent or bleak content, does `tone` include `heavy` or `dark`?
