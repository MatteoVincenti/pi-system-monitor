# Security

## Report a vulnerability

Use [Report a vulnerability](https://github.com/MatteoVincenti/pi-system-monitor/security/advisories/new) in the Security tab. Only the maintainer reads it. Do not open a public issue.

Say which commit you use, what an attacker can do, and how to reproduce it. Remove your passwords, tokens and addresses from the text. The project has one maintainer and cannot promise a response time.

## Supported versions

Only the current state of the default branch receives security fixes.

## In scope

- A default of this repository that exposes the machine or its data more than the README says.
- A password or a token that a script or a container writes to a log or to a file that others can read.
- A way to make one of the scripts run a command that the user did not ask for.

## Out of scope

- A vulnerability of Grafana, InfluxDB, Prometheus, Telegraf, Loki, Alloy, Homarr, Portainer or Watchtower. Report it to that project. An outdated or badly configured image in this repository is in scope.
- A stack that its owner published on the Internet. The ports are meant for a local network, and Telegraf reads the whole disk of the host.
