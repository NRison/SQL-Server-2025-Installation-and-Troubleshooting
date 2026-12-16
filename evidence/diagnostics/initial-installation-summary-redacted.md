# Sanitized Installation Summary (Excerpt)

The original SQL Server 2025 Enterprise Developer installation failed during Database Engine Services setup.

- Requested action: Install
- SQL Server version: 17.0.1000.7 (SQL Server 2025)
- Instance: default instance (`MSSQLSERVER`)
- Feature: Database Engine Services
- Setup result: Failed
- Setup exit code: `-2061893606`
- Feature error: `0x851A001A`
- Setup description: “Wait on the Database Engine recovery handle failed.”
- Setup rule warning: `LargeSectorSizeCheck` — one or more disks intended for SQL Server data reported a physical sector size greater than 4 KB.

The SQL Server error log at the time also recorded misaligned log I/O and termination during startup of the `master` database. Machine names, usernames, SIDs, device identifiers, and absolute local paths have been omitted. Original raw logs are not included.
