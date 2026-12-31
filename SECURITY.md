# Security policy

## Reporting a vulnerability

Report a vulnerability privately through GitHub private vulnerability reporting: open the [Security tab](https://github.com/mdws-org/freewallet-mobile/security) of this repository and choose "Report a vulnerability". Do not open a public issue for a vulnerability.

This repository continues [jdogresorg/freewallet-mobile](https://github.com/jdogresorg/freewallet-mobile) and is maintained by one person. There is no response-time commitment. A problem in the upstream app should also be reported to upstream.

## Scope

This fork does not build or publish the app. The repository has no releases, the fork has no app store listing, and CI does not build anything. Before this policy was added, every commit in the repository was upstream's, the most recent from 2019-03-16.

In scope is the source in this repository: the Sencha Touch application under `app/`, `app.js`, `index.html`, `uri-schemes.html`, and the JavaScript libraries vendored under `resources/js/`.

Out of scope: FreeWallet Mobile builds distributed by anyone else, including upstream's, and the third-party servers the app talks to (Counterparty API, block explorers, price sources).

## Checks that run

- `.github/workflows/scorecard.yml`: OpenSSF Scorecard, weekly and on every push to `master`, with results published to the Scorecard API and uploaded to code scanning.
- CodeQL code scanning, configured as a repository setting.
- Dependabot version updates for GitHub Actions, configured in `.github/dependabot.yml`. The repository has no package manifest, so Dependabot does not track the vendored libraries.
- GitHub secret scanning with push protection.

## Known risks

### Vendored libraries

The libraries under `resources/js/` are copies committed by upstream and are not listed in any manifest, so no dependency alert covers them. They include bitcore-lib 0.13.19, which derives keys and signs (`resources/js/util.bitcore.js`) and embeds elliptic 3.0.3, plus elliptic 6.3.1 inside its Node `crypto` shims. Both elliptic copies are older than every elliptic release that fixes a signing advisory, and [GHSA-848j-6mx2-7j84](https://github.com/advisories/GHSA-848j-6mx2-7j84) has no fixed release at all. They are recorded here because this fork publishes nothing built from them. Anyone who builds the app from this source gets them as they are.

### BlockTrail API key in upstream history

A BlockTrail API key is in upstream history, in `app/controller/Main.js` at upstream commit `2bf69c0` (2016-09-04). It is not present at the current `master`. It belongs to the upstream author's account on a service that no longer operates, so this fork cannot rotate it, and the history is not rewritten.
