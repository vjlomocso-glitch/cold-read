# Cold Read

> Small AI experiment, released into the public domain (Unlicense). Made by one person working with AI assistants. Anyone may reuse, fork or adapt it. No guarantee of usability, correctness, stability or maintenance. Archived: not accepting changes.
> **Status: Partial**, the page and its worked example open anywhere; live reads need an AI connected to the page, which only happened by itself inside claude.ai.

See how a prompt reads to someone who doesn't know what you mean.

You write a prompt. An AI that sees only those words says how it would take them: the default reading, other readings a careful reader could have, which of your words pulled each way, and what it couldn't make out at all. You keep what you *actually* meant in a private box that is never sent, and hold the readings up against it.

## Try it

Open `index.html` in a browser. The worked example shows the idea: a question about picking an orange that reads as a question about apples. Your drafts stay in your browser.

## Connect an AI

Outside claude.ai the **Cold read** button stays off, because nothing answers it. The page asks for one function, `sample`, so you can supply your own. Put this before the page's main script and fill in the middle:

```html
<script>
window.claude = {
  use: async (name) => name !== 'sample' ? null : async (prompt, { signal, onText }) => {
    onText();                          // tells the page that writing has begun
    const text = await askYourModel(prompt, signal);   // your own call, to a model on your machine or a server
    return { text };                   // the model's whole answer, as text
  }
};
</script>
```

This hook was tried with a made-up answer, not with a real model. Don't put an API key into a page that other people can open: send the call through a small server of your own.

The whole prompt is in `buildPrompt()` in `index.html`. It is the most reusable part: you can also paste it into any chat by hand and read the JSON it gives back.

## Good to know

- The answer comes back as JSON. `sanitizeJson()` repairs most LaTeX backslashes that models forget to escape. It runs only when the JSON doesn't parse, so an unescaped `\neg` can still slip through as a line break followed by "eg".
- **Read ×3** asks three times, because one cold reading is one sample.
- The page loads its text fonts from Google Fonts. Delete the three `<link>` lines at the top to stop that; it then uses your system's fonts.
- It is a prototype, written as one file. There are no tests.

## Licence

The page is in the public domain under [the Unlicense](UNLICENSE). KaTeX 0.16.11, by Khan Academy and contributors, is bundled in `vendor/katex/` and, with its styles and fonts, inside `index.html`. It keeps its own MIT licence: [vendor/katex/LICENSE](vendor/katex/LICENSE).
