# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.2] - 2026-10-26

### Security

- **Require TLS for cleartext AUTH** — when `SMTP__TLS_CERT`/`SMTP__TLS_KEY` are configured, `AUTH PLAIN` is now only accepted after STARTTLS upgrades the connection; cleartext authentication is refused. Without TLS configured, cleartext AUTH remains available for trusted/local networks.

### Maintenance

- Renamed Prometheus alert rules in `deployments/prometheus/smtp-server.yaml`.

## [0.1.0] - 2026-07-20

### New Features

- **Grafana dashboard** — added a bundled dashboard for SMTP server metrics under `deployments/grafana/dashboards/smtp-server.json`.

## [0.0.1] - 2026-05-27

### New Features

- **Initial release** — SMTP server that receives emails and forwards them as SMS through the SMSGate REST API.
  - Recipient-domain validation and phone number extraction from the email local part
  - `AUTH PLAIN` with optional STARTTLS; SMTP credentials passed through to SMSGate for per-user authentication
  - Prometheus metrics and `/health` probes
  - HTTP API with Swagger/OpenAPI documentation at `/api/v1/docs`

[unreleased]: https://github.com/android-sms-gateway/email-to-sms/compare/v0.1.4...HEAD
[0.1.2]: https://github.com/android-sms-gateway/email-to-sms/compare/v0.1.1...v0.1.2
[0.1.0]: https://github.com/android-sms-gateway/email-to-sms/compare/v0.0.1...v0.1.0
[0.0.1]: https://github.com/android-sms-gateway/email-to-sms/releases/tag/v0.0.1
