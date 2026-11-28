# Release Notes — Management-PCR v1.1.0

**Release date:** 2026-11-28  
**Status:** Public release — functional, not production-ready

D-IPCR is a Flask + MySQL implementation of the Philippine Strategic Performance Management
System (SPMS) / Individual Performance Commitment and Review (IPCR) workflow for an academic
college environment. It covers the full faculty performance cycle: target cascading, multi-role
review, locking, evidence submission, scoring, and the printable IPCR form.

## What's included

- Faculty performance targets cascaded through the institutional hierarchy
- Multi-stage review by the RET Chair, Program Chair, and Dean, with item-level feedback
- Dean Draft IPCR Studio, including auto-built IPCRs for chairs and the Dean
- IPCR target locking and commitment
- Evidence submission with supervisor verification
- SPMS scoring using Quantity, Efficiency, and Timeliness, rolled into weighted categories
  with a Final Weighted Rating and Adjectival Rating
- Printable IPCR form matching the official SPMS layout
- Email notifications, with console fallback when SMTP is not configured
- Audit trail for system actions
- Docker Compose deployment and WSGI support for production web servers
- A separate wiki service serving the user manual

## Repository changes in this release

This is the first documented public release. Earlier iterations were not individually
versioned; v1.1.0 consolidates them.

- `db/schema.sql` is now the single source of truth for the database schema. The development
  migration scripts in `old MDS/` were removed; databases from older builds must be rebuilt
  from the schema file.
- The test reset script now lives at `db/reset_for_clean_test.sql`.
- The regression suites were consolidated under `tests/` and run offline:
  `python -m unittest discover -s tests -t .`
- Internal planning, audit, and scratch documents were removed from the public tree.
  Setup and QA documentation were updated to match the current layout.

## Requirements

- Python 3.10+
- MySQL 8
- Docker Engine + Docker Compose v2 (optional, for container deployment)

## Deployment

The application has been tested with a WSGI deployment and with
[Coolify](https://github.com/coollabsio/coolify) using the repository's `docker-compose.yml`.
Docker setup instructions are in the [README](README.md#method-a-docker); full configuration
details are in [SETUP.md](SETUP.md).

## Known issues

- Workflow and validation edge cases may still exist in less common paths.
- Some UI behavior is inconsistent between dashboards.
- The database schema may still change before a stable release.
- `tests/test_notifications.py` reports five failing assertions. These failures predate this
  release; the other regression suites pass.

## Documentation

- [README.md](README.md) — overview and installation
- [SETUP.md](SETUP.md) — full setup, schema, and configuration guide
- [SYSTEM_WORKFLOW_DOCUMENTATION.md](SYSTEM_WORKFLOW_DOCUMENTATION.md) — architecture and
  end-to-end workflow specification
- [TEST_SCRIPT.md](TEST_SCRIPT.md) — manual QA checklist for all six roles
- [TEST_CASES_PER_USER.md](TEST_CASES_PER_USER.md) — per-role test case specification

## Contributors

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/oks328">
        <img src="https://github.com/oks328.png" width="100px;" alt="oks328"/><br />
        <sub><b>oks328</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/yaspartame">
        <img src="https://github.com/yaspartame.png" width="100px;" alt="yaspartame"/><br />
        <sub><b>yaspartame</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/kyarin">
        <img src="https://github.com/kyarin.png" width="100px;" alt="kyarin"/><br />
        <sub><b>kyarin</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/Eieindesu">
        <img src="https://github.com/Eieindesu.png" width="100px;" alt="Eieindesu"/><br />
        <sub><b>Eieindesu</b></sub>
      </a>
    </td>
  </tr>
</table>
