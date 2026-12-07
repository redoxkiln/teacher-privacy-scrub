For teachers. Personal project. Not affiliated with or endorsed by any school.

# Sharing your teaching tools on GitHub safely, with an AI assistant doing the technical work

This is the routine I use to put teaching methods and small tools on GitHub. I don't
code. An AI assistant does the technical work, and I approve every step. The routine is
built around one worry: that something I publish could point back to my school, my
colleagues, my students or my tests.

## The rules I set before starting

Write these into your AI assistant's standing instructions (a project's instructions, or
a note it reads first), so you don't have to repeat them.

- **Nothing about the school.** No school name or web address, no colleagues, students,
  courses, rooms or schedules, anywhere: not in files, folder names, comments, commit
  messages or account settings.
- **Never upload a real school file.** No Word files, PDFs, slides or photos from school.
  Everything is rewritten from scratch in plain text, and every example is invented. If
  the example is a lab or project, use one you don't actually run.
- **No test material.** No real or realistic test questions, answer keys, or grading
  schemes for work you assign. Nothing from colleagues' tests or secure exams.
- **Nothing about how you write tests.** How you build wrong answers, which topics weigh
  most, how you store questions, how long tests run. A student could use any of it.
- **Teachers only.** Nothing that is meant to be handed to students.
- **AI never grades.** If an AI tool is used with student work, it only writes a report. A teacher reads and checks that report, and decides every grade and mark themselves.
  The report must be easy to read, laid out like a scoring guide: it follows the
  assignment's own numbering, says in plain words what looks right or wrong on each line
  with a short tag (for example **[U]** for a missing unit), and ends with a list of
  anything it is unsure of for the teacher to check. It never gives a score.
- **A required first line.** Every README opens with: "For teachers. Personal project.
  Not affiliated with or endorsed by any school."
- **Private first.** Every new repository starts private. It only goes public after the
  checks below, and after I say yes.
- **I approve every save and upload.** The assistant asks before it commits, pushes,
  creates a repository or changes who can see one.

## Set up your GitHub account once

1. Clear the **Company** field in your GitHub profile. Keep the bio general, with no
   school name.
2. In GitHub Settings, Emails, tick **Keep my email addresses private** and **Block
   command line pushes that expose my email**.
3. Use GitHub's private "noreply" email address (shown on that page) as your commit email.
   Your real email then never appears in your repositories.
4. Do the work on your **personal** computer, not a school-managed one, and not in a
   folder that syncs to a school cloud account.

## The two checks before anything goes public

**1. An automatic word check.** Keep a private list of words that identify your school on
your own computer, outside the repository. A script reads every file, file name, commit
message and author name before every save and stops anything that matches, plus common
giveaways like email addresses, room numbers and real-looking names. Before going public,
it checks every old version too, because GitHub keeps them all. The script in this repository does this.

**2. A student red-team review.** A fresh AI session that knows nothing about you reads
the whole repository while pretending to be a clever, sneaky student hunting for any edge
on your tests. Anything it finds gets cut. The prompt is in `review/student-red-team.md`.

The assistant shows me both results. I read them, and only then do I switch the
repository to public.

## How a session usually goes

1. I describe what I want in plain words.
2. The assistant builds it in a private working folder, from scratch, with invented
   examples.
3. It runs the word check and fixes anything flagged.
4. It tells me exactly what it wants to save and upload, and asks.
5. I give a specific OK, for example "push the worksheet update to GitHub", not just
   "yes".
6. For anything going public, it runs both checks and shows me the results first.

## If something slips through

- **Not saved yet:** fix it. Nothing leaked.
- **Saved but not uploaded:** have the assistant undo the save. Nothing left your
  computer.
- **Uploaded to a private repository:** don't make it public. Remove it from the history,
  or start a fresh repository from a clean copy, then run the full history check again.
- **Already public:** make it private straight away, then clean it up. Assume anything
  that was public for any length of time may have been copied.

## Keep in mind

- The word check only knows the words you give it. More is safer.
- No check can tell if an example is too close to a real one. Read for that yourself.
- Follow your school's and district's rules about sharing your work.

This guide is licensed under CC BY-NC-SA 4.0 (LICENSE-CC-BY-NC-SA-4.0.txt). See NOTICE for how the rest of the repository is licensed.
