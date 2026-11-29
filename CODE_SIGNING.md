# Code signing policy

Windows release artifacts of this project are intended to be signed through the SignPath Foundation open-source program.

Free code signing provided by [SignPath.io](https://signpath.io), certificate by [SignPath Foundation](https://signpath.org) (once the project is accepted).

## Team roles

- Committers and reviewers: [chartpulseio](https://github.com/chartpulseio)
- Approvers: [chartpulseio](https://github.com/chartpulseio)

## Build and release

- Every release binary is built from this public repository by GitHub Actions (`.github/workflows/release.yml`); nothing is built or signed by hand.
- Only tagged releases (`v*`) are submitted for signing.

## Privacy policy

This program will not transfer any information to other networked systems unless specifically requested by the user or the person installing or operating it. The app only opens https://chartpulse.io, whose privacy policy is at https://chartpulse.io/legal.php?p=privacy.
