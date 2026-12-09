![Typewriter Entries — A quiet place to write.](img/typewriter_entries_banner.png)

[Try the prototype](https://laumujica.github.io/typewriter_entries/).

# Typewriter Entries

**A quiet place to write.**

I once found a simple typewriter app for my phone. It gave me a place to write without thinking about fonts, layouts, or settings. When the app disappeared, I couldn’t find another one that felt quite as simple.

Years later, I started building my own. I began Typewriter Entries on **August 11, 2023**.

Typewriter Entries is a small digital space for writing one thing at a time. It takes inspiration from the feeling of a typewriter: sit down, find the words, and let the page fill up. No panels to arrange, no formatting decisions to make before you begin.

Writing can feel fragile. An idea arrives in a particular moment, and the fear of losing it can interrupt the thought you’re trying to capture. Inspiration is a little like fire: each flame is a moment of light that won’t happen in quite the same way again. When those moments follow one another, they create a sense of continuity—a flow that can be difficult to return to once it’s interrupted.

That’s why the experience also needed a way to keep your work. Your draft saves as you write, and finished entries can be saved and exported as PDFs. You can keep them as a record or take them to other tools—including AI—when you’re ready to revise, check grammar, or work on the format.

For me, this is the step between pencil and paper and a more complex digital workflow: a place to let the writing be raw, stay with one thought, and focus on the words before deciding what to do with them.

## The experience

1. Write a title and a text. The unfinished draft is saved automatically in this browser as you type, so you can return to it after accidentally closing the page.
2. Select **Save entry** to add it to **Saved entries**. Entries are saved to Firebase when available, with a local copy; if the cloud is unavailable, they are saved in this browser.
3. Open an entry and download a multipage A4 PDF with its title and recorded entry date in the document and file name, using the same Special Elite typeface as the editor.

![Typewriter Entries writing interface, September 2026](img/screenshot_mvp_sep26.png)

*MVP interface, September 2026.*

This is an experimental MVP. Drafts and locally stored entries can be lost if browser site data is cleared, and access to anonymously saved cloud entries can also depend on that browser. Download a PDF to keep a copy of writing that matters.

## What I built

I designed the focused writing flow and visual direction, then built the interface in HTML, CSS, and JavaScript. The PDF is created in the browser with jsPDF and an embedded typeface. The site is published with GitHub Pages. I used Firebase Realtime Database and anonymous authentication to learn how to connect a small web product to persistent storage without interrupting the writing flow with a sign-in screen.

I returned to the project in 2026 to repair saving and PDF export, refine the responsive layout, and document how the product has evolved. It remains a place for me to experiment with product design and editorial workflows.

## What comes next

- Export an editable Word document for the next stage of writing and revision.
- Explore optional account recovery so entries can be found across devices.
- Test the writing experience with people before expanding the feature set.

## Project files

- `index.html` and `styles.css`: writing interface and responsive layout.
- `js/script.js`: editor, saved entries, draft recovery, and Firebase connection.
- `js/pdfGenerator.js`: dated A4 PDF export.
- `database.rules.json`: Firebase Realtime Database rules.
- `fonts/`: bundled Special Elite font and its license.
- [Original 2023 process log](docs/archive/README-2023.md): preserved as an archive of the first version.

**Laura Mujica · 2026 ⚡**<br>
[lauramujica.com](https://lauramujica.com/)
