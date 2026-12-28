# Security policy

OpenBox is alpha software. Do not treat it as a hardened malware-analysis appliance.

## Safe-use defaults

- The control server listens only on `127.0.0.1`.
- QEMU guests have no virtual network adapter by default.
- No host directory or physical USB device is passed through to a guest.
- Uploaded files are kept in a vault and are never executed or unpacked by the host application.
- Upload and virtual hardware resource limits are enforced by the API.

## Reporting a vulnerability

Do not include live malware, personal data, or sensitive files in a public issue. Describe the affected version, environment, and a minimal safe reproduction instead. For a serious issue, contact the repository maintainer privately before publishing details.
