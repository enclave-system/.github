# Enclave

**A high-security operating system ecosystem in which sensitive data never leaves a sealed network.**

Enclave is not a hardened desktop distribution and not a set of firewall rules on top of a general-purpose OS.
It is a closed ecosystem of purpose-built, immutable systems. Each system does exactly one job, boots only
signed code, and powers itself off if anything about its integrity is wrong.

## How it works

```
 Client (amnesic)  ──WireGuard──▶  Gateway  ──▶  Terminal server  ──SMB3, encrypted──▶  File server
 displays only                     only door      all work happens here                  data never leaves
                                                  │
                                                  └──▶ Admin console · Import sluice · Backup (ciphertext only)
```

- **Clients only display.** They run amnesic, store nothing, and talk to nothing but the organization's own VPN gateway.
- **Work happens inside.** Documents are opened and edited on a locked-down terminal server; files stay on the file server.
- **Data never leaves.** There is no path out of the enclave for plaintext data. Backups leave only as ciphertext; the keys stay inside.
- **Everything is encrypted**, at rest and in transit, with hybrid post-quantum key exchange where available.

## Security foundations

- Own hardened Linux kernel, signed modules, lockdown mode
- Secure Boot with the organization's own keys; signed unified kernel images
- Read-only, dm-verity protected system; no package manager, no login shell in production
- TPM 2.0 bound, integrity-protected encrypted state with anti-rollback counters and signed revocation epochs
- FIDO2 / passkey authentication everywhere
- Fail closed: integrity or policy violations power the system off

## Repositories

| Repository | Purpose | Status |
|---|---|---|
| [enclave-base](https://github.com/enclave-system/enclave-base) | Shared hardened OS foundation for every Enclave system | in development |
| [enclave-client](https://github.com/enclave-system/enclave-client) | Amnesic, display-only thin client | planned |
| [enclave-gateway](https://github.com/enclave-system/enclave-gateway) | WireGuard VPN gateway, the only way in | planned |
| [enclave-terminal](https://github.com/enclave-system/enclave-terminal) | Terminal server with sandboxed office and file tools | planned |
| [enclave-console](https://github.com/enclave-system/enclave-console) | Admin web console: users, devices, configuration, audit | planned |
| [enclave-sluice](https://github.com/enclave-system/enclave-sluice) | One-way import sluice with inspection | planned |
| [enclave-backup](https://github.com/enclave-system/enclave-backup) | Encrypted backups, inside and outside, keys never leave | planned |
| [enclave-fileserver](https://github.com/enclave-system/enclave-fileserver) | Encrypted file storage for the terminal server | planned |

## Conventions

- All code and documentation are in English. User interfaces are multilingual (English and German first) with dark and light mode.
- Every repository has a `main` (stable) and a `dev` (integration) branch.
- Changelogs follow [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

> Enclave is under active development and not yet ready for production use.
