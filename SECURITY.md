# Security policy

This policy covers NeuralOps Nexus as a whole: the installer and the `neuralops` command in this repository, the server image `noamanfaisal/neuralops` they install, and the hosted web app at [neuralopsnexus.ai](https://neuralopsnexus.ai).

## Reporting a vulnerability

Please don't report a security problem in a public issue, pull request or discussion.

Report it privately through GitHub instead. Open this repository's [Security tab](https://github.com/noamanfaisal/neuralops-get/security) and choose **Report a vulnerability**. Only you and the maintainers can see the report.

If that button isn't there, open an issue that asks the maintainers for a private way to send a report, and leave every detail of the problem out of it.

A report helps most when it names:

- the part that's affected (installer, `neuralops` command, server or web app) and its version (`neuralops status` prints the server's)
- the steps that reproduce it
- what an attacker could do with it

## Supported versions

Security fixes ship in a new release, and only the latest release gets them. `neuralops update` backs up your data and then moves the server to the latest release.
