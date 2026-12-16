# Installation and Troubleshooting Walkthrough

## Scope

This document records the troubleshooting sequence observed while installing SQL Server 2025 Enterprise Developer Edition on a Windows 11 x64 computer and connecting with SSMS. It is a case study of one installation, not a universal installation recipe. Machine-specific account names, computer names, SIDs, drive letters, and absolute paths have been removed.

## 1. Install the client and database engine

- SSMS was installed first.
- SQL Server 2025 Enterprise Developer Edition was then selected for the local Database Engine.
- Developer Edition was chosen for non-production development and learning.
- The default instance name was `MSSQLSERVER`.

**Concept:** SSMS is the management client. SQL Server Database Engine is the service that stores databases and executes queries. Installing SSMS alone does not install the Database Engine.

## 2. Initial failure

The first SQL Server setup attempt failed with setup exit code `-2061893606`, Database Engine feature code `0x851A001A`, and the message “Wait on the Database Engine recovery handle failed.” The setup summary also included a `LargeSectorSizeCheck` warning. The initial SQL Server error log showed misaligned log I/O followed by a fatal termination while starting `master`.

## 3. Diagnose the storage-sector report

The following command was run in an elevated Command Prompt. Replace the placeholder with the drive being investigated:

```cmd
fsutil fsinfo sectorinfo <DRIVE_LETTER>:
```

Initial values recorded:

| Field | Initial value |
|---|---:|
| LogicalBytesPerSector | 512 |
| PhysicalBytesPerSectorForAtomicity | 4096 |
| PhysicalBytesPerSectorForPerformance | 65536 |
| FileSystemEffectivePhysicalBytesPerSectorForAtomicity | 4096 |

PowerShell identified the disk as an NVMe SSD and reported a physical sector size of 65,536 bytes. The Windows `stornvme` driver query showed the driver in the Running state. The exact SSD model and driver file path are not reproduced.

## 4. Back up and adjust the NVMe registry setting

A registry export was created before the change. The destination below is a placeholder; choose a secure backup location outside the repository:

```cmd
reg export "HKLM\SYSTEM\CurrentControlSet\Services\stornvme" "<BACKUP_FILE_PATH>" /y
```

The registry value was checked and was not present. The following multi-string value was then added, following the sector-size workaround used in this case:

```cmd
REG ADD "HKLM\SYSTEM\CurrentControlSet\Services\stornvme\Parameters\Device" /v "ForcedPhysicalSectorSizeInBytes" /t REG_MULTI_SZ /d "* 4095" /f
```

It was verified with:

```cmd
REG QUERY "HKLM\SYSTEM\CurrentControlSet\Services\stornvme\Parameters\Device" /v "ForcedPhysicalSectorSizeInBytes"
```

After restarting, `fsutil fsinfo sectorinfo <DRIVE_LETTER>:` reported 4,096 bytes for both physical-sector values.

**Caution:** Registry changes affect storage-driver behavior. Back up the registry first, confirm the exact driver and hardware, and consult current Microsoft guidance before applying this workaround on another computer. Do not copy registry changes blindly to a different machine.

## 5. Inspect the SQL Server instance

The SQL Server Setup Discovery Report listed Microsoft SQL Server 2025, the default instance (`MSSQLSERVER`), Database Engine Services, Enterprise Developer Edition, version `17.0.1000.7`, and `Configured: Yes`. “Configured: Yes” did not prove that the service could start; the service query was still required.

## 6. Diagnose error 945 and the model database path

The first service check showed `MSSQLSERVER` stopped. An attempt to start it returned service-specific error 945. The SQL Server `ERRORLOG` identified failure to open `model.mdf`, Windows operating system error 3 (path not found), failure to open/create the referenced `modellog.ldf`, and error 945 (database `model` could not be opened).

The error log referenced an inaccessible build/source path on a different drive, while the SQL Server DATA directory contained the expected system database filenames (`master.mdf`, `mastlog.ldf`, `model.mdf`, `modellog.ldf`, and MSDB files). Exact drive letters and absolute paths are intentionally omitted. The evidence indicated that the Database Engine was trying to access model database files through a path that did not exist on the machine. The repository does not claim to know why that path was embedded or configured.

## 7. Rebuild attempt and account correction

A system-database rebuild was attempted using SQL Server Setup's `REBUILDDATABASE` action. Early attempts failed because the Windows account supplied to setup did not match the actual local account. The identity was checked using `whoami`, `whoami /user`, and `net user`. The account was verified locally and the rebuild command was corrected. The actual account name and SID are omitted. The rebuild was invoked in quiet mode. The expected `Summary.txt` was not present in the inspected log folder, so rebuild completion was not independently established from that summary.

**Important:** A system-database rebuild replaces system databases and resets SQL Server system-level configuration, logins, jobs, and related customizations. Use only when appropriate, preserve required data/configuration, and follow Microsoft's current documentation for the exact SQL Server version. This case involved a fresh installation with no user databases to preserve.

## 8. Start and validate the service

The following command was run in an elevated Command Prompt:

```cmd
net start MSSQLSERVER
```

The verified output was: `The SQL Server (MSSQLSERVER) service was started successfully.` This is the key service-level success point in the case study.

## 9. Connect with SSMS

Connection properties were Database Engine, server name `localhost`, Windows Authentication, Encrypt set to Mandatory, and Trust Server Certificate enabled for this local learning instance. The first connection attempt failed because the local server certificate chain was not trusted. Enabling **Trust Server Certificate** for the local development connection allowed SSMS to connect. Object Explorer displayed the local instance and SQL Server version `17.0.1000.7`. Account and computer identifiers have been removed from the screenshot evidence.

**Security note:** Do not treat trusting an untrusted certificate as a production solution. Production systems should validate certificates and use trusted certificate authorities in accordance with security policy.

## 10. Final validation query

```sql
SELECT
    @@SERVERNAME AS ServerName,
    @@VERSION AS SQLServerVersion,
    SYSTEM_USER AS CurrentLogin,
    GETDATE() AS ConnectionTime;
```

The screenshot evidence confirms the successful SSMS Object Explorer connection. The next learning step is to run this query and then create a separate simulated healthcare practice database.
