# Repo Rules

This is a **public** repo of personal AWS certification study notes. Assume anyone can read every commit, including old ones.

## Content

- **No company data.** No names, architectures, screenshots, account details, or code from any employer or client.
- **No secrets.** No access keys, passwords, tokens, or AWS account IDs. Use placeholders such as `123456789012` and `<your-bucket-name>`.
- **No real exam questions.** No exam dumps, and no questions remembered from a real exam. In the mistakes log, record the concept, not the question text.
- **Notes in my own words.** Don't paste from AWS docs, courses, or practice tests. Link to the source instead.
- Claude may explain, quiz, and review, but leaves the "My notes" sections for me to write unless I ask.

## Workflow

- Never commit directly to `main`. Work on a branch and open a pull request.
- Ask me before committing, pushing, or deleting anything.
- Review `git diff` for the content rules above before every commit.

## Conventions

- Start each new service note from `services/_template.md`, named in lowercase with hyphens: `services/s3.md`.
- Keep notes short: bullets and tables over paragraphs.
- Prices, limits, and exam facts change. Link the AWS page and add the date checked.
