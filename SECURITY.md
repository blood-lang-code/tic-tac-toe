# Security policy

## Report a vulnerability privately

[Send a private vulnerability report](https://github.com/blood-lang-code/tic-tac-toe/security/advisories/new) to the repository maintainers. Keep the details out of public issues, comments and pull requests until the maintainers coordinate disclosure with you.

Include the affected commit or deployment URL, a minimal example, expected and observed behavior, and the impact. If a browser is involved, name the browser and version. Remove secrets, account details and personal data from logs or screenshots.

## Supported versions

Security fixes target the current `main` branch and its Pages deployment. Older downloads and forks do not have a separate maintenance branch. Rebuild from the fixed revision to update an offline copy.

## What to review

- A shared game link reveals its position and match score. Keep private information out of links.
- The game uses static files. Report unexpected script execution, unsafe serialization or unexpected network requests.
- A local build executes code from the checkout. Review incoming changes before building them on a machine with credentials.
- Pull requests run with read-only repository access. Keep publishing credentials out of validation jobs. Check every toolchain digest and action commit against its upstream release before changing a pin.
