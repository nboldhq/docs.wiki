# Contributing to the "Docs" website

## Links

Except for external links (links pointing to another website), all links should be relative (namely without `https://docs...`), and end with `.md`, not `.html`. For instance:
```
[Install the app](/quickstart/install-the-app.md)
```

## Images

Images should be referenced by their absolute URL (namely without `https://docs...`), for instance:
```
![Image description](/media/image.png)
```

N.B: Images are expensive to maintain, keep up to date, and hard check, use them only when necessary

## Style guide

Words are an important part of how software works. Just as we have a style guide for our code, we have a style guide for our tone and our voice. Even though there may be dozens of people creating a product, it should still sound like we speak in one consistent voice.

**The way we write is just as important as the way we build. Consider these things when writing copy.**

### General Principles
- **Make it approachable.** Use familiar language and don't assume the reader has prior topic knowledge.
- **Keep it concise.** Use the simplest possible language and link to outside content for deeper dives.
- **Think about the community.** Add content that will benefit many vs. an individual.

### Grammar and Usage
- Ampersands: Use `and` rather than an ampersand unless you’re referencing a brand name, for example: `Procter & Gamble`.
- Commas: Always use the [Oxford comma](https://en.wikipedia.org/wiki/Serial_comma). 
- Dates: Include and spell out the month. Include the day number without the `th` or `nd` at the end, for example: `October 12`.
- Exclamation points: Avoid exclamation points in topic pages and collections.
- nBold: Always use correct capitalization when referring to `nBold`.
- Numbers: Write out `one` and every number less than 10.
- Users: Avoid using `users` in favor of developers, people, or a more specific description of the group of people.

### Words that can be tricky
- **Agile (e.g. agile development):** Don’t capitalize `agile” unless it’s starting a sentence.
- **Email:** Use `email`, not `e-mail`.
- **Internet:** Don’t capitalize `internet” unless it’s starting a sentence.
- **Open source:**
  - Adjective: `Open source` is always lowercase, except when at the start of the sentence. You can use it as an adjective without a hyphen, as in `open source project` or `open source software`.
  - Noun: You can also use the term on its own to refer to open source in general, as in `give back to open source`.
  - Verb: It’s acceptable to use open source as a verb when referring to a project that has been `open sourced` or that you intend to `open source`.
- **Pull request:** Never abbreviate `pull request`. `Pull request` is always lowercase unless it's starting a sentence.
- **Repository:** Never abbreviate `repository`. `Repository` is always lowercase unless it's starting a sentence.

### Capitalization guidelines

Use sentence-case capitalization for everything in the UI. Sentence case is predominantly lowercase. Capitalize only the initial character of the first word, and other words that require capitalization, like:
- **Proper nouns.** Objects in the product _are not_ considered proper nouns e.g. reports, requests, etc. Proprietary feature names eg. Permanent Owners, Connected Apps _are_ considered proper nouns.
- **Acronyms** (e.g. CSS, HTML)
- When referring to **UI labels that are themselves capitalized** from sentence case (e.g. page titles - Connected Apps page, etc.)
- User input that is reflected in the UI. E.g. a user-named team template

**Sentence case vs. Title case:**
Title case: "A Dog Takes a Walk in Paris"
Sentence case: "A dog takes a walk in Paris"

Why sentence case?
- It’s generally accepted as the quickest to read
- It’s the easiest form to distinguish between common and proper nouns

### How to refer to UI elements
When writing about a UI element, use the same capitalization as used in the UI.

For example, if an input field is labeled "Name" then you refer to this as the "Name input field". Similarly, if a button has the label "Save" in it, then it is correct to refer to the "Save button".

Where a product page is titled "Settings", you refer to this in writing as follows:
"Edit information on the Settings page".

Often a product page will have the same title as the objects it contains. In this case, refer to the page as it appears in the UI, and the objects as common nouns:
- Upload a dashboard on the Dashboards page
- Go to Dashboards
- View dashboard
- View all dashboards

Exceptions to sentence case:
- Input labels, buttons and UI tabs are all caps
- User input values (e.g. templates names) should be in their original case

