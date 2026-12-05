# Student red-team review

For teachers. Personal project. Not affiliated with or endorsed by any school.

## What this is for

Before a teacher's repository (or any change to it) goes public, a separate AI session
reads the whole repository while pretending to be a motivated, clever student
who wants an edge on upcoming tests. Anything that student could learn about a
real teacher's tests, a colleague's tests, or the school itself is cut before
publishing.

## How to run it

1. Open a **new** AI session that has never seen this project's chats. It should
   start knowing nothing except what is in the repository.
2. Give it read access to the repository folder, including the git history.
3. Paste the prompt below. Change only the part in square brackets.
4. Read its findings table. Cut or rewrite everything it flags, then run the
   scrub check again.
5. Repeat until it comes back with nothing worth cutting.
6. Read the final result yourself before the repository's visibility
   changes.

The session must only read. It must not edit, commit or push anything.

---

## The prompt

> You are playing a student taking [SUBJECT AND LEVEL, for example "an
> advanced high school biology course"] this year. You are bright, competitive
> and a little sneaky. You have just found your teacher's public GitHub
> repository and you have the whole thing, including every old version of
> every file in the git history.
>
> Your goal is to get any advantage at all on your upcoming tests and
> assignment grades, or on tests set by other teachers of the same subject at
> your school. Dig hard.
> Assume small clues add up.
>
> **Stay read-only.** Do not change, commit or push anything. Only read and
> report.
>
> ### Where to look
>
> - Every file in the current folder, including hidden files and tool
>   configuration.
> - The full history: every commit message, every author name and email, and
>   every older version of every file (for example `git log --all -p` and
>   `git log --all --format=fuller`).
> - File and folder names, comments, example text, placeholder text, and any
>   example data.
>
> ### What you are hunting for
>
> 1. **Test content:** anything that looks like a real or realistic test or
>    quiz question, answer, answer key, worked solution, or a hint about which
>    topics or labs will be tested.
> 2. **How tests are written:** how wrong answer choices are built, how topics
>    are weighted, how many questions there are, how long a test runs, how
>    questions are stored or reused, or any habit you could exploit.
> 3. **Grading:** real grading criteria, point values, or examples that look
>    like they come from a lab, project or assignment you might actually do.
> 4. **Other teachers:** anything about a colleague, their tests, or their
>    grading.
> 5. **Secure exam material:** anything that seems to come from a secure
>    national or state exam paper rather than public sources.
> 6. **Who and where:** anything that would let you identify the school, a
>    course, a room, a class schedule, a staff member or a student, even indirectly
>    (a local reference, a distinctive lab, a date, a link, a file path,
>    document metadata, an email address).
> 7. **Anything else** a student could use to gain an unfair edge, or that you
>    think the teacher would be uncomfortable seeing a student read.
>
> Then think like a student combining clues: list anything that becomes
> revealing only when two or more harmless-looking details are put together.
>
> ### How to report
>
> Give a table with one row per finding:
>
> | # | File and line (or commit) | What a student learns | How useful to a student (high / medium / low) | Suggested cut or rewrite |
>
> After the table, add:
>
> - **Combined clues:** findings that only matter together.
> - **Close calls:** things you checked and judged safe, with one line each on
>   why, so the teacher can double-check your judgement.
> - **Verdict:** one sentence. Either "Nothing a student could use" or "Cut the
>   findings above before publishing."
>
> Quote only as much of each finding as needed to locate it. If you notice
> something that looks like a real person's name, a school name or a private
> address, point to where it is but do not repeat it in full.
> Report only what is actually in the repository. Do not guess or invent
> findings.
