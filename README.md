# TicketDesk — Security Review

A vulnerability analysis of **TicketDesk, a fictional Flask/SQLite app** built with intentional security flaws for practice.

I used Semgrep to identify potential issues, checked them through code review and local tests, then documented the findings and suggested fixes. All accounts and data were fictional.

📄 **[Read the report](./TicketDesk_Report.pdf)**

## What I looked at

- Origin checks — not enough evidence to confirm a vulnerability.
- MD5 password storage — confirmed weakness.
- Passwords in logs — confirmed exposure.
- SQL injection — confirmed on fictional records.
- SSRF — simulated only, no real network access.
- XSS — confirmed inside a sandboxed preview.

## What I learned

A scanner alert isn't proof. Reading the code, testing the behavior, and knowing the limits of a test matter just as much.

This repo contains only the report and this README. The PDF includes screenshots and proposed fixes, not verification of the later code changes.

AI helped with the lab setup, learning, and report structure. I ran the documented tests and supplied the screenshots.
