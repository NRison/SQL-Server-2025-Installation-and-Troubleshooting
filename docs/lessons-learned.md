# Lessons Learned

## Technical lessons

1. **Separate the client from the engine.** SSMS is the administration client; the SQL Server Database Engine is the service that hosts databases.
2. **Read the setup summary before guessing.** The first setup summary identified Database Engine Services as the failed feature and flagged a physical-sector-size warning.
3. **Use the right diagnostic tool for the layer.** `fsutil` inspected storage-sector reporting; PowerShell identified the disk and driver; `sc` and `net start` checked the Windows service; SQL Server `ERRORLOG` exposed database startup failures; SSMS validated client connectivity.
4. **A configured instance is not necessarily a running instance.** The Discovery Report showed the feature configured, but the service was stopped.
5. **Error 945 is a symptom, not a root-cause explanation.** The accompanying SQL Server log exposed a path-not-found condition for the `model` database files.
6. **Account names must be exact.** `whoami` and `net user` resolved incorrect account strings used in rebuild attempts.
7. **Certificate encryption and certificate trust are separate concerns.** A local encrypted connection can still fail if the certificate chain is not trusted.
8. **Verify every repair.** The post-restart sector report and successful `net start` output were important evidence. The rebuild's missing Summary.txt is documented as a limitation rather than assumed successful.

## UAT analyst skills that transfer

- Reproduce an issue and record the exact error.
- Capture before/after evidence.
- Identify the failing component.
- Trace symptoms to diagnostic logs.
- Distinguish observed facts from hypotheses.
- Apply one controlled change at a time.
- Re-test and document the result.
- Explain residual risks and limitations.

## What I would improve next time

- Save the initial and final setup logs to a clearly named evidence folder immediately.
- Record each command, its shell (Command Prompt vs PowerShell), and its output.
- Capture the full error-log context around the first failure.
- Confirm the actual Windows account name before invoking setup with an administrator-account parameter.
- Verify setup completion from the correct log artifacts rather than inferring success from the absence of console errors.
- Keep a change log for registry modifications and retain the backup outside the repository.
