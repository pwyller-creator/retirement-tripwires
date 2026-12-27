# Security Policy

This is a personal, local-only tool: a Python monitor that reads public market and macro data and shows a traffic-light status on the owner's own Windows machine. It runs no server and accepts no network input.

## Reporting a vulnerability

Please report security problems privately instead of opening a public issue.

- Email **contact@fallout76er.com** with "Security" in the subject line.
- Include the affected file, what you found, and steps to reproduce it.

This is a one-person hobby project, so there is no bounty and no guaranteed turnaround. I will read every report and aim to reply within a week.

## Secrets

API keys and personal portfolio data are kept in local files that are not tracked by git (`config.ini`, `portfolio_data.py`). If you ever see a real key, account value or personal detail anywhere in this repository or its history, please report it using the contact above so it can be rotated or removed.

## Not financial advice

This tool is a personal risk monitor. Its output is not investment advice, and a bug in it is not a security issue unless it exposes data or lets someone run code.
