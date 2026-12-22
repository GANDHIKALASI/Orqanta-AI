# Security Policy

Orqanta AI is a research prototype. It is **not** for direct vehicle
control, safety-critical systems, or production deployment.

## Reporting a vulnerability

Please report security issues privately via GitHub Security Advisories
("Report a vulnerability" under the Security tab) or by opening an issue
without sensitive details and asking for a private channel. Do not include
secrets or credentials in reports.

## Notes

- Prebuilt binaries and the model file are committed artifacts; verify them
  against checksums when published, and build/run only in trusted
  environments. Checksums are planned (see audit backlog).
- First-run setup may download model/engine artifacts from Hugging Face if
  they are not already present; inference itself runs locally.
