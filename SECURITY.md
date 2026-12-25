# Security Policy

## Supported Versions

Security fixes are applied to the latest published minor release line of each `ai*js` package, the `main` branch of `aisprite-studio`, and the live [islumina.org](https://islumina.org) site.

| Project | Supported |
|---------|-----------|
| `aiecsjs`, `aispritejs`, `aiaudiojs`, `aieventjs`, `aifsmjs`, `aiquadtreejs`, `aipooljs`, `aibridgejs` | Latest minor release line on npm |
| `aisprite-studio` | `main` branch |
| [islumina.org](https://islumina.org) | Live site |

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub issues or pull requests.

Instead, report vulnerabilities privately through GitHub's Private Vulnerability Reporting on the affected repository:

`https://github.com/islumina/<repository>/security/advisories/new`

If the report concerns islumina.org, spans multiple repositories, or you are unsure which repository applies, open a private security advisory on [`islumina/.github`](https://github.com/islumina/.github/security/advisories/new).

Please include:

- The affected package or repository and version/commit
- A clear description of the vulnerability and its potential impact
- Minimal reproduction steps or a proof-of-concept

We aim to acknowledge reports within 5 business days and coordinate a fix and disclosure timeline with the reporter before publishing an advisory.
