# Security policy

## Reporting a vulnerability

Please **don't open a public issue** for security problems. Use GitHub's private
[“Report a vulnerability”](../../security/advisories/new) form on this repository instead.
Include what you found, how to reproduce it, and the impact. You'll get a reply within a week.

In scope: anything in `SKILL.md` or the page it builds that could let a third party
(an invite, an email, a web page, a shared link) read the tracker's data, change it,
run actions, or leak data out — for example prompt-injection paths that bypass §8,
XSS in the page spec, or a way to widen a scheduled run's privileges.

## Design summary

See the **Security** section of the README for the threat model and mitigations.
The key rules live in `SKILL.md` §8 (*Security and care*) and are referenced from every mode.
