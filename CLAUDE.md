# Linha 38 — context for Claude

This repository is the shared memory for **Linha 38 Real Estate** (https://linha38.com).
It is connected to a Claude Project, so everything here is what Claude knows about
the business when it writes website copy, listings, Instagram posts or any other content.

Owner: Bruno. Website and tech: Bohdan.

## How to use this repo

Read the file that matches the task before writing anything:

| Task | Read first |
| --- | --- |
| Any content at all | `brand/voice.md`, `brand/company.md` |
| A property listing or a post about a property | `listings/` (the property's own file) |
| Instagram / social media | `social/instagram.md`, recent files in `social/posts/` |
| Website pages and copy | `website/pages.md` |
| Who we write for | `brand/audience.md` |
| Words and terms | `brand/glossary.md` |

## Rules

1. **Never invent facts.** Prices, areas, typologies (T1, T2…), addresses, energy
   ratings, availability and amenities come only from `listings/` or from Bruno.
   If something is missing, leave a clearly marked `[TO CONFIRM]` gap and ask.
2. **Two languages.** Content is published in Portuguese (European Portuguese, not
   Brazilian) and English. Write both unless asked otherwise. Portuguese is not a
   word-for-word translation — it should read as if written in Portuguese.
3. **Status matters.** Check a property's status (Available / Reserved / Sold)
   before promoting it. The live source of truth is the admin at linha38.com/admin.
4. **Follow the voice** in `brand/voice.md`. When Bruno corrects a draft, record the
   lesson there so it isn't repeated.
5. **Keep this repo current.** Finished posts go in `social/posts/`, approved copy in
   the matching folder. Fill the `TODO` sections as information arrives.
