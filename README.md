# ✉️ Header trace

**Where did this email really come from?**

Header trace is a web tool that reads the hidden technical headers of an email and explains, in plain language, the route the message took, whether its sender was verified, and which details look suspicious. Everything runs inside the browser, and the page is blocked from making any network request, so the email never leaves the user's device.

![A phishing sample: route timeline and findings](docs/screenshots/overview.png)

## What it does

- **Traces the route.** Rebuilds the chain of mail servers from the `Received` lines, with the delay at each step. It separates the steps recorded by the recipient's own mail provider (reliable) from those written by the sender's side (forgeable), and flags timestamps that run backwards.
- **Reads sender verification.** Interprets the SPF, DKIM and DMARC results and notices when a check passed for the wrong domain.
- **Catches mismatches.** Reply-To or bounce addresses on a different domain, a display name that hides another address, duplicate `From` headers.
- **Spots look-alike domains.** Digit and letter swaps such as `paypa1`, one-character misspellings, brand names buried inside other domains, and homograph attacks that mix Latin with Cyrillic or Greek letters.
- **Reads Arabic.** Decodes encoded subjects and sender names, including Arabic text.

Every finding comes with an explanation of why it matters and the exact header lines it was based on.

![A look-alike domain that passes every authentication check](docs/screenshots/lookalike.png)

This second sample shows why the checks are layered: SPF, DKIM and DMARC all pass, because the attacker owns the fake domain and configured it correctly. Only the look-alike analysis exposes it.

## How it is built

- **TypeScript with zero dependencies.** The whole tool compiles into a single HTML file.
- **Private by design.** A Content-Security-Policy blocks outbound connections, so the privacy claim can be verified in the browser's Network tab.
- **Safe with hostile input.** Email headers are controlled by attackers, so values are only ever displayed as text, never as HTML, and every pattern is length-bounded.
- **Evidence instead of a score.** There is deliberately no "87% phishing" figure. Each result explains what was seen and why it matters.
- **Modular checks.** Each check is a small independent function, which keeps the code easy to test and extend.
- **95 automated tests** covering the parsers, every check, sample messages, and pathological inputs.

## Skills demonstrated

Email authentication (SPF, DKIM, DMARC) · phishing and spoofing analysis · defensive and secure coding · TypeScript · automated testing · UI design with Arabic and right-to-left text support

## Author

Built by REMAS ([@rllhv](https://github.com/rllhv)).
