# Diagnostic Commands Used

Run administrative commands only in an elevated terminal. These examples are generalized. Replace placeholders with values appropriate to your own installation. Do not publish machine-specific command output.

## Identify storage-sector reporting

```cmd
fsutil fsinfo sectorinfo <DRIVE_LETTER>:
```

## Identify physical disks

```powershell
Get-PhysicalDisk |
Format-Table FriendlyName, MediaType, BusType, LogicalSectorSize, PhysicalSectorSize -AutoSize
```

## Check the Windows NVMe driver

```powershell
Get-CimInstance Win32_SystemDriver |
Where-Object {$_.Name -eq "stornvme"} |
Select-Object Name, State, StartMode, PathName
```

## Export the NVMe driver registry key before a change

Use a secure destination outside the repository. Do not upload the registry export.

```cmd
reg export "HKLM\SYSTEM\CurrentControlSet\Services\stornvme" "<BACKUP_FILE_PATH>" /y
```

## Check / add the sector-size workaround value

```cmd
REG QUERY "HKLM\SYSTEM\CurrentControlSet\Services\stornvme\Parameters\Device" /v "ForcedPhysicalSectorSizeInBytes"
REG ADD "HKLM\SYSTEM\CurrentControlSet\Services\stornvme\Parameters\Device" /v "ForcedPhysicalSectorSizeInBytes" /t REG_MULTI_SZ /d "* 4095" /f
```

**Do not apply this registry change to another device without checking current Microsoft guidance, hardware, and driver.**

## Check SQL Server service state / start the default instance

```cmd
sc query MSSQLSERVER
net start MSSQLSERVER
```

## Identify the current Windows account (do not publish the output)

```cmd
whoami
whoami /user
net user
```

These commands can reveal a username, computer name, and SID. Keep raw output private; redact it before sharing.

## Find the SQL Server Database Engine error log

Discover the installed log location locally; do not publish the resulting absolute path.

```powershell
Get-ChildItem "$env:ProgramFiles\Microsoft SQL Server" -Filter ERRORLOG -Recurse -ErrorAction SilentlyContinue |
Select-Object -ExpandProperty FullName
```

Then read the appropriate log using a local placeholder:

```powershell
Get-Content "<SQL_SERVER_ERRORLOG_PATH>" -Tail 60
```

## Find SQL Server setup.exe under Setup Bootstrap

```powershell
Get-ChildItem "$env:ProgramFiles\Microsoft SQL Server\170\Setup Bootstrap" -Filter setup.exe -Recurse -ErrorAction SilentlyContinue |
Select-Object -ExpandProperty FullName
```

Do not paste the resulting absolute path into a public repository. Replace it with a generic placeholder in documentation.

## SSMS connection validation query

```sql
SELECT
    @@SERVERNAME AS ServerName,
    @@VERSION AS SQLServerVersion,
    SYSTEM_USER AS CurrentLogin,
    GETDATE() AS ConnectionTime;
```
