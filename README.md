# SQL Server 2025 Installation & Troubleshooting Case Study

A hands-on Windows case study documenting the installation, diagnosis, repair, and first successful SSMS connection for **Microsoft SQL Server 2025 Enterprise Developer Edition**.

> **Outcome:** The SQL Server 2025 Database Engine service started successfully, and SSMS connected to the local `localhost` instance using Windows Authentication.

## Project purpose

This repository demonstrates practical desktop/database setup and troubleshooting skills: reading setup logs, diagnosing storage-sector compatibility, checking Windows services and registry configuration, identifying system database startup failures, and validating a successful client connection. It is a portfolio case study—not a claim of production DBA experience or a Facets implementation.

## Final environment

| Component | Result |
|---|---|
| Operating system | Windows 11, x64 |
| Database platform | SQL Server 2025 Enterprise Developer Edition |
| SQL Server version | 17.0.1000.7 |
| Instance | Default instance (`MSSQLSERVER`) |
| Client | SQL Server Management Studio (SSMS) |
| Connection target | `localhost` |
| Authentication | Windows Authentication |
| Final validation | `MSSQLSERVER` service started; SSMS Object Explorer connected |

## Repository contents

```text
sql-server-2025-installation-troubleshooting-redacted/
├── README.md
├── docs/
├── commands/
└── evidence/
    ├── README.md
    ├── REDACTION-REPORT.md
    ├── diagnostics/
    └── screenshots/
```

All 37 supplied screenshots are retained. Visible usernames, computer names, SIDs, absolute local paths, and selected device/connection identifiers have been obscured in the screenshot copies. See [`evidence/REDACTION-REPORT.md`](evidence/REDACTION-REPORT.md).

## Troubleshooting timeline

1. **Initial installation failure:** Database Engine setup failed with `0x851A001A` / recovery-handle error.
2. **Storage-sector investigation:** `fsutil` and PowerShell showed a 65,536-byte reported physical sector size on the NVMe drive.
3. **NVMe driver verification:** The Windows `stornvme` driver was running.
4. **Registry workaround:** The `ForcedPhysicalSectorSizeInBytes` multi-string value was added after exporting a registry backup. Following a restart, `fsutil` reported 4,096 bytes for both physical-sector values.
5. **Instance investigation:** Setup Discovery Report identified the default instance and Database Engine Services feature.
6. **System database startup failure:** The service returned error 945. The SQL Server error log identified inaccessible `model.mdf` and `modellog.ldf` file paths. Exact paths and drive letters are omitted.
7. **Repair attempt:** A system-database rebuild was invoked. Early attempts were rejected because the supplied Windows account identifier did not match the local account. The account was verified locally and the command was corrected. The rebuild's completion was not independently established from a `Summary.txt` in the inspected log folder.
8. **Successful service start:** A later `net start MSSQLSERVER` command returned “The SQL Server (MSSQLSERVER) service was started successfully.”
9. **SSMS connection:** SSMS initially rejected the local server certificate because it was not trusted. Enabling **Trust Server Certificate** for this local development connection allowed the connection to succeed.

## Important technical notes

- The storage-sector change addressed the original 64 KB sector-reporting incompatibility. It did not, by itself, resolve the subsequent `model` database file-path problem.
- The rebuild attempt's completion was not independently confirmed from a setup summary. The verified outcome is the later successful service start and SSMS connection.
- `Trust Server Certificate` is documented here only for a local learning instance. Production environments should use certificates issued by a trusted authority and follow organizational security policy.
- SQL Server Developer Edition is for development, testing, and learning—not production workloads.
- The project uses no real member, patient, claims, or other healthcare data.

## Reproduce / validate the final state

After installing SQL Server 2025 and SSMS, verify the service from an elevated Command Prompt:

```cmd
sc query MSSQLSERVER
```

When the service is running, connect in SSMS with server name `localhost` and Windows Authentication. For a local learning instance, trust the server certificate only when appropriate.

Run this query to validate the connection:

```sql
SELECT
    @@SERVERNAME AS ServerName,
    @@VERSION AS SQLServerVersion,
    SYSTEM_USER AS CurrentLogin,
    GETDATE() AS ConnectionTime;
```

## Skills demonstrated

- SQL Server installation and instance discovery
- Windows command-line and PowerShell diagnostics
- Reading SQL Server Setup logs and Database Engine `ERRORLOG`
- NVMe storage-sector troubleshooting
- Registry backup and controlled configuration change
- Windows service troubleshooting
- SQL Server system database startup diagnosis
- SSMS connection and certificate troubleshooting
- Technical documentation and evidence organization

## Privacy and publication

This redacted version removes visible Windows usernames, computer names, SIDs, absolute local paths, and selected device/connection identifiers from the screenshot copies and documentation. Original raw setup logs, registry exports, SQL Server database files, and unredacted screenshots are intentionally excluded. Redaction is not a guarantee; inspect all images and rendered Markdown pages again before public release.

## Next project

A separate repository can focus on SQL practice and a simulated healthcare UAT case study (member enrollment, eligibility, provider, claims, and synthetic 834/837 validation). This installation repository remains a separate infrastructure/setup case study.
