# Mission Statement

This repository is a fork of [TEAMMATES](https://github.com/TEAMMATES/teammates), the free peer-feedback tool for students and instructors. It is maintained by Jose Ottati, Sam Stewart and Mazen Malas for COMP 312 (Open Source Software) at Loyola University Chicago.

TEAMMATES reached end of service in October 2026. We forked it so we could finish the work we had started on upstream issue [#14360](https://github.com/TEAMMATES/teammates/issues/14360), "Expose shared query param keys to the front-end", and keep that work public and usable by anyone who picks the project up after us.

## What we aim to do

- **Finish what we started.** Complete issue #14360 so that the front end and the back end share one list of query parameter keys instead of repeating the same strings in two places.
- **Leave the code better than we found it.** Every change should keep the app's behaviour the same and make future changes safer.
- **Follow the project's own standards.** We keep TEAMMATES' coding style, lint rules, tests and pull request workflow, as described in the [developer guide](docs/index.md) and the [vision and principles](docs/vision-principles.md).
- **Work in the open.** All changes go through pull requests on this repository, with a description of what changed and how it was tested.
- **Respect the license.** TEAMMATES is licensed under GPLv2. This fork keeps that license and the original copyright notices.

## How we work together

Contributors to this fork follow the TEAMMATES [Code of Conduct](.github/CODE_OF_CONDUCT.md), based on the Contributor Covenant. In short: be respectful, give and accept constructive feedback, and keep discussion focused on the work. Because the original TEAMMATES team no longer runs the project, report a problem in this fork by opening an issue on this repository or by contacting one of the three maintainers directly, instead of using the upstream moderators' email address.

What we changed, and what is left, is described in [docs/comp312/CHANGES.md](docs/comp312/CHANGES.md). How to test it is described in [docs/comp312/TESTING.md](docs/comp312/TESTING.md).
