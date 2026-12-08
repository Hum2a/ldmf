# Security policy

## Supported versions

| Version | Supported |
| --- | --- |
| 0.1.x (current `master`) | Yes |

This repository publishes a public website and a NewsAPI proxy. There are no older release branches.

## Reporting a vulnerability

Please do not open a public issue for a security problem.

Report it privately through GitHub:

[https://github.com/Hum2a/ldmf/security/advisories/new](https://github.com/Hum2a/ldmf/security/advisories/new)

If you cannot use advisories, contact Humza Butt ([@Hum2a](https://github.com/Hum2a)) with:

- what is affected (page, route, or `server/index.js`)
- steps to reproduce
- the impact you expect
- a suggested fix, if you have one

You should receive an acknowledgement within a few days. If you do not, follow up on the same advisory.

## What to include

The news proxy returns upstream error text to clients and stores `NEWS_API_KEY` only in the host environment. Reports about leaked keys, open CORS, or anything that exposes that key are in scope. Do not include a live key in the report; redact it.

## Disclosure

Please give the maintainer time to ship a fix before writing about the issue in public. Credit is offered unless you ask to stay anonymous.
