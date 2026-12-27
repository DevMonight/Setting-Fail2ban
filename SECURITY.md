# Security Policy

## Configuration Checks

This repository contains a sample Fail2ban configuration for Debian- and
Ubuntu-based systems using systemd. The configuration syntax has been checked
with `fail2ban-client -t` using these packages:

| Distribution | Fail2ban package | Check |
| --- | --- | --- |
| Debian 13 (trixie) | `1.1.0-8` | Passed in a container |
| Ubuntu 24.04.5 LTS | `1.0.2-3ubuntu0.1` | Passed in a container |

The containers did not run systemd, so service startup, SSH log processing,
and ban/unban behavior have not been validated.

## Reporting a Vulnerability

Please do not publish credentials, personal data, or details that could put a
real system at risk in a public issue. If GitHub private vulnerability
reporting is enabled for this repository, use it to report a vulnerability.
Otherwise, contact the repository maintainer privately.

Include the affected file, the relevant software and version, steps to
reproduce the issue in an authorized test environment, and the potential
impact. Do not include secrets or information about systems you do not own or
have permission to test.
