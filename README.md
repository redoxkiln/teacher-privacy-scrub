For teachers. Personal project. Not affiliated with or endorsed by any school.

# Teacher Privacy Scrub

A safety check for teachers who want to share their own teaching tools or methods on
GitHub without giving away anything about their school, colleagues, students or tests.

Every time you save work to your repository, a small script reads every file, every file
name, the commit message and the author name. If it finds something that could point back
to your school, it stops the save and tells you where the problem is.

It was built for a teacher who does not code and does the technical work with an AI
assistant. The steps below are written so an AI assistant can carry them out with you.

## What it catches

**Your own private list of words.** You keep a short list of words that identify your
school: its name, nicknames and web address, colleagues, room names, course names and
codes, the titles of labs or projects you actually run, and class codes from your learning
system. The list stays on your own computer, outside the repository, and is never
uploaded. The script reads it there. Matching ignores capitals, accents and punctuation,
and also finds words run together in web addresses and file names.

**Common giveaways, with no setup.** Email addresses, school web domains, named schools
and districts, learning-system and shared-drive links, course and section IDs, room
numbers, class periods and bell schedules, phone numbers, student ID numbers, computer
folder paths that show a user name, realistic first names in examples, original document
files (Word, PDF, slides, spreadsheets), hidden data inside photos, and system clutter
files.

**Things worth a second look.** Possible course codes and test language (answer keys,
rubrics, point values, class averages) are listed for you to read, without stopping the
save.

**The whole history.** Before a repository goes public, one command checks every old
version of every file, every commit message and every author name, because GitHub keeps
all of them.

## What it cannot do

- It only knows the private words you give it.
- It cannot read words inside a picture.
- It cannot tell whether an example is too close to a real one. A person has to read for
  that. `SCRUB-CHECKLIST.md` lists what to read for, and
  `review/student-red-team.md` has a prompt that asks an AI to read your repository the
  way a sneaky student would.

## The routine around it

`PUBLISHING-SAFELY.md` describes the whole routine this check is part of: the rules to give
your AI assistant, the GitHub settings to change once, and what to do if something slips
through.

## Setting it up

You need Git and Python 3.8 or newer. The script uses nothing else.

1. Copy `tools/`, `.githooks/`, `.gitignore` and `.gitattributes` into your repository.
   If you already have a `.gitignore`, add the lines from this one to yours.
2. Open `tools/scrub-config.txt`. Put in the name you want on your commits, and the
   sentence every README must start with (or leave it empty).
3. Make a folder called `scrub-private` **next to** your repository folder, not inside it.
   Copy `tools/scrub-terms.example.txt` into it, name the copy `terms.txt`, and fill it in.
   Never paste this list into a chat, an email or the repository.
4. In your repository folder, switch the automatic check on:
   `git config core.hooksPath .githooks`
5. Set your commit name and your GitHub private email address (GitHub Settings, Emails,
   the address ending in `users.noreply.github.com`):
   `git config user.name "Your Name"` and `git config user.email "<your noreply address>"`
6. Run `python tools/scrub.py doctor`. It should end with `SETUP OK`.

## Everyday use

You do not have to do anything. The check runs by itself before every save (commit) and
every upload (push). You can also run it by hand:

| Command | What it does |
|---|---|
| `python tools/scrub.py check` | Checks every file in the folder now |
| `python tools/scrub.py history` | Checks every old version too. Run it before going public. |
| `python tools/scrub.py doctor` | Checks that setup is complete |
| `python tools/scrub.py strip photo.jpg` | Removes hidden data from a PNG, JPEG or SVG |

Matches from your private list are shown masked (like `F******** A******`), so the
output is safe to show an AI assistant. If a built-in check flags something that is
genuinely safe, add the exact words to `tools/scrub-allow.txt`. Your private words can
never be allowed this way.

## Before anything goes public

1. Keep the repository **private** on GitHub while you work.
2. Run `python tools/scrub.py history`. It must pass.
3. Run the student red-team review in `review/student-red-team.md`.
4. Read both results yourself. Only then change the repository to public.

## License

Software (code and apps) is under the PolyForm Noncommercial License 1.0.0. Written materials (guides, worksheets, prompts, docs) are under CC BY-NC-SA 4.0. See LICENSE, LICENSE-CC-BY-NC-SA-4.0.txt and NOTICE at the top of the repository. Teachers, schools (public or private), districts, nonprofits and students may use, share and adapt all of it for free, with credit to Andrew Irvine. No selling and no paywalls. If you have a use that doesn't fit, open an issue and ask. This covers only Andrew Irvine's own work: bundled third-party libraries keep their own licenses (see NOTICE). Versions published before December 6, 2026 were under Apache 2.0, and copies obtained then keep those terms.
