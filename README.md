# vikunja-mail-parser (fork)

Fork of [weselinka/vikunja-mail-parser](https://github.com/weselinka/vikunja-mail-parser).
Setup, environment variables and Docker usage are unchanged; see the original README there.
This file only lists what the fork changes.

## Changes

### Due dates from email text

New tasks get a due date taken from the email. The original sets no due date.

- The subject and body are searched for a date phrase in English or Spanish,
  e.g. "tomorrow", "in 10 days", "on Friday", "22 de diciembre", "15/01/2027".
- The sender's own text is searched first. Quoted or forwarded content
  (`---- Forwarded message ----`, `On ... wrote:`) is only used if the sender's
  own text has no date.
- Bare numbers such as years ("2025") or prices ("30,00") are ignored. A purely
  numeric match only counts in day/month form like `22/12` or `2026-12-22`.
- "today" / "hoy" sets the due time to one hour from now. Other dates that
  resolve to the past are moved one day forward (for times like "5pm"). If the
  date is still in the past, or more than two years ahead, it is skipped and
  the next match is tried.
- If nothing matches, the task is created without a due date, as before.
- Languages are set in `DATE_LANGUAGES` in `mail_parser.py`.

### Dependencies

`dateparser` is installed in both `Dockerfile` and `Dockerfile-oneshot`.

### Logging

The parsed due date is printed when an email is processed and when the task is created.
