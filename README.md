# Israel Gov Contact

A Claude Code plugin for contacting Israeli government and municipal offices through their own channels: pick the
office, write the letter in Hebrew, fill the official web form, and keep the reference number.

## Skills

| Skill | What it does |
|---|---|
| **`jerusalem-mayor-office-inquiry`** | Write to the Jerusalem Mayor's office (לשכת ראש העיר): Hebrew letter (PDF attachment optional), the office's inquiry form with every field mapped (2026-12-02), the user enters the ID number and solves the reCAPTCHA, the reference number is recorded. Optional email copy |

## Conventions

- The user always types their own ID number and solves any CAPTCHA. The plugin never stores either.
- Hebrew email goes through `rtl-skills` (HTML, `dir="rtl"`).
- Field maps carry the date they were read; official forms change, so re-read the DOM when one fails.

## Related plugins

- `israel-agent-skills`: `jerusalem-municipality-report` (106 hotline), `jerusalem-council-meetings`.
- `israel-foi`: freedom-of-information requests.
- `rtl-skills`: Hebrew letters and email.

MIT licence.
