# CoreIT WMI Health & Repair

**Version:** 4.3.0 Hybrid  
**Platform:** Windows 10 / Windows 11 client  
**Script:** `CoreIT-WMI-Health-v4.3.ps1`  
**Date:** 16 December 2026

## 1. Purpose

CoreIT WMI Health & Repair is a PowerShell tool that detects problems in the Windows Management Instrumentation (WMI) infrastructure and applies evidence-based, staged repairs.

- Avoids unnecessary repairs, repository resets, or service restarts on healthy devices.
- Repeats functional tests after repairs and reports the outcome through a process exit code.
- Creates recovery checkpoints for the WMI repository and performance counters whenever possible.
- Can be executed through enterprise deployment tools without user interaction.

**Scope limitation:** No general-purpose WMI tool can guarantee the detection and repair of every unknown or vendor-specific provider failure. Exit 0 means that this tool's mandatory checks completed successfully.

## 2. Requirements

- Windows 10 or Windows 11 client operating system.
- Local administrator or SYSTEM privileges.
- Windows PowerShell 5.1; x64 PowerShell on x64 Windows. PowerShell 7 is not supported directly.
- At least **1 GB or three times the repository size** in free disk space (whichever is greater) for repository repair. At least **3 GB** for DISM/SFC.
- An appropriate maintenance window for operations that may interrupt services.

Child PowerShell processes are started with `-NoProfile -NonInteractive -ExecutionPolicy Bypass`. Persistent execution policy, security product settings, firewall settings, and DCOM security settings are not modified.

## 3. Usage

### Standard execution

From an elevated Windows PowerShell 5.1 session:

```powershell
.\CoreIT-WMI-Health-v4.3.ps1
```

No parameters are required for standard execution. The script performs checks first and automatically applies repairs when necessary. This is not a read-only audit mode.

### Enterprise automation (e.g., PDQ Deploy)

Run the following from the script directory using native Windows PowerShell with administrator/SYSTEM privileges:

```powershell
& "$env:SystemRoot\System32\WindowsPowerShell\v1.0\powershell.exe" -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Bypass -File ".\CoreIT-WMI-Health-v4.3.ps1"
exit $LASTEXITCODE
```

When launching 64-bit Windows PowerShell from a 32-bit deployment process, use `Sysnative` instead of `System32`. Obtain the script from a trusted source and verify its integrity before deployment.

## 4. Diagnostic and repair workflow

1. **Infrastructure checks:** Operating system, WMI and RPC services, core WMI files, signatures, free disk space, registry, and pending operation state.
2. **Repository verification:** Consistency check using `winmgmt /verifyrepository`.
3. **Functional WMI checks:** CIM classes, local COM/DCOM, operating system, processes, services, disks, registry, Security Center, WMI performance data, and selected providers.
4. **Cross-validation:** Comparison of WMI results with independent SCM, registry, .NET, and native Windows sources.
5. **Staged repair:** Only when the relevant conditions are satisfied:
   - Start Winmgmt; change its startup type to Automatic if it is Disabled.
   - Recycle WmiPrvSE provider processes after a confirmed query timeout and, if necessary, perform a controlled Winmgmt restart.
   - Perform native salvage if repository corruption is confirmed.
   - Compile trusted, relevant local MOF files selectively for class or registration problems.
   - Repair performance counters with backups.
   - Run DISM/SFC when there is sufficient evidence of system component problems.
   - As a last resort, reset the repository with a validated backup when confirmed corruption persists.
6. **Final verification:** Functional tests, event delivery, namespace/class/provider inventory, and dependent service status. No automatic system reboot is performed.

The repair sequence may vary according to the type of fault. Not every stage runs on every device.

## 5. Changes in V4.3

| Area | New behavior |
|---|---|
| WmiMonitorID | Class schema is mandatory; monitor instance queries are separate and hardware-dependent. Zero instances and explicit `Not Supported` results are INFO. |
| Monitor repair | Actual class/provider registration errors are FAIL; a controlled Winmgmt restart may be performed if needed. Hardcoded `WmiCore.mof` repair has been removed. Only verified local MOF matches may be used. |
| AutoRecover | `WriteAttributes` permission alone on an ancestor of an existing protected path no longer blocks repair. MOF file ACLs, reparse points, and whether missing paths can be created are still checked. |
| Repository salvage | If the attempt to obtain a valid backup ends in a definitive native error, salvage without a backup may be attempted when all other safety conditions are met. |
| Repository reset | Never performed without a validated backup. |
| Dependent services | Uses the SCM dependency tree rather than hardcoded product names. Previously running manual-start services and automatic dependents are recovered; previously stopped manual-start services are not forcibly started. |
| Event log | XML `EventData` and `UserData` are parsed; 5858 records whose result code cannot be read are counted separately. |
| Service cross-check | A brief retry is performed for transient mismatches. Persistent discrepancies remain WARN/incomplete verification and do not trigger DISM on their own. |

## 6. Repository repair safety policy

| Condition | Salvage | Reset |
|---|---|---|
| Corruption confirmed twice and a valid backup exists | Allowed if prerequisites are met | Allowed only as a last resort |
| Native backup completes with a definitive error | Allowed as an exception if other safety conditions are met | Prohibited |
| Backup timeout, uncertain state, or invalid/modified backup | Prohibited | Prohibited |
| AutoRecover path safety cannot be verified or an unsafe path is present | Prohibited | Prohibited |
| Insufficient free space or unverified infrastructure | Prohibited | Prohibited |

A native repository backup must be a non-empty regular file; its size and SHA-256 hash are checked. These checks do not prove that the backup can be restored. A backup of a corrupted repository may itself be corrupted.

**Important:** When unbacked salvage is permitted as an exception, restoration of the pre-operation state cannot be guaranteed. This is logged as `UNBACKED SALVAGE ATTEMPT`, and default rollback does not silently fall back to an older backup.

## 7. Rollback

To restore the most recent eligible repair checkpoint:

```powershell
.\CoreIT-WMI-Health-v4.3.ps1 -Rollback
```

To select a specific RunId:

```powershell
.\CoreIT-WMI-Health-v4.3.ps1 -Rollback "<RunId>"
```

Replace RunId with the actual GUID found in the log or backup directory. Before restoring, the script also attempts to back up the current state; rollback is blocked if that is not possible.

- Only integrity-verified repository/counter checkpoints with recorded changes, from the same device and matching OS build/UBR/edition/architecture, can be used.
- **DISM/SFC, service startup configuration, and third-party application changes are outside the scope of rollback.**
- Restoring the repository may affect active WMI clients and dependent applications.
- This method cannot restore the state preceding an unbacked salvage operation.
- Automatic repair is not performed after rollback; verification is run instead. If the original fault returns, the result may not be Exit 0.

## 8. Exit codes

| Code | Meaning | Operational interpretation |
|---:|---|---|
| 0 | HEALTHY / REPAIRED | Mandatory functional checks passed. Historical or optional warnings may remain. |
| 1 | WARNING OR INCOMPLETE | Current warning, incomplete mandatory check, time limit, or required reboot. |
| 2 | UNRESOLVED FAILURE | An active failure remains or a dependent service could not be recovered. |
| 3 | TOOL ERROR | Script, execution environment, or logging/reporting error. |
| 4 | REPAIR BLOCKED | Repair was blocked because safety, infrastructure, backup, or other prerequisites were not met. |
| 5 | MUTATION UNCERTAIN | Completion of a previous or current system-changing operation could not be confirmed. |
| 6 | ANOTHER INSTANCE | Another CoreIT WMI Health execution is already active. |

For automation tools such as PDQ, **only 0** should be accepted as success. Use the process exit code and the `COREIT_WMI_EXIT=<code>` console line as the authoritative result.

Exit 0 does not require all historical events to disappear. In particular, historical WMI Activity events, optional monitor queries, and incomplete general inventory are not, by themselves, proof of a failure.

## 9. Logs, backups, and persistent mutation interlock

Main log:

```text
C:\ProgramData\CoreIT-WMI-v4\wmi_repair.log
```

A unique RunId is generated at the start of each execution. The log records checkpoints, PASS/WARN/FAIL/UNKNOWN/SKIP/INFO results, command outcomes, timeouts, repair actions, and final status.

- The existing log is appended to. If it is 4 MB or larger at the beginning of a new execution, it is archived.
- The most recent three archived logs are retained; the active log is not deleted.
- Backups are stored under `C:\ProgramData\CoreIT-WMI-v4\<RunId>\`.
- After successful verification, the latest three valid, compatible checkpoints with recorded changes are retained. Uncertain, invalid, or investigation-related records may be preserved.
- No general JSON health report is generated. Internal rollback manifests and mutation interlock files may use JSON/CLIXML.

Important internal files:

| File | Purpose |
|---|---|
| `rollback-manifest.json` | Backup identity, size, SHA-256, change tracking, and compatibility information |
| `repository-1.bak` / `repository-2.bak` | Native WMI repository backup |
| `lodctr-System32.txt` / `lodctr-SysWOW64.txt` | Performance counter backups, if created |
| `dependent-recovery-pending.clixml` | Outstanding dependent service recovery obligations |
| `mutation-pending.json` | Persistent interlock against uncertain system-changing operations |

Do not blindly delete the interlock file when Exit 5 occurs. First confirm that the operation has actually completed and review the log. A marker reliably identified as predating a new Windows boot may be cleared automatically on the next run. Prefer a controlled **Restart** rather than relying on shutdown with Fast Startup.

## 10. Time limits and service continuity

| Operation | Timeout |
|---|---:|
| General probe | 30 seconds by default |
| Monitor instance query worker | 20 seconds |
| Deep inventory | 210 seconds |
| Repository verification | 120 seconds |
| Repository backup | 300 seconds |
| Salvage / reset / repository restore | 600 seconds |
| MOF compilation | 120 seconds |
| Service recovery worker | 240 seconds |
| DISM | 1,800 seconds |
| SFC | 1,200 seconds |
| Total child process budget | 5,400 seconds (90 minutes) |

Some checks have their own timeout values. When a child process times out, the tool attempts to terminate the process it launched; it cannot guarantee that Windows service, kernel, disk I/O, or servicing operations have actually stopped. No new repairs are started while a system-changing operation remains uncertain.

Winmgmt restart and repository operations may briefly interrupt WMI-dependent services. The previously captured SCM service plan is used to recover active and automatic dependent services, whose states are then verified independently. Failure to recover a required dependent service is treated as an unsuccessful result.

## 11. Enterprise pilot and known limitations

V4.3 has undergone static code, sample XML, and policy logic checks. End-to-end repair, reset, and rollback testing on real Windows systems has not yet been completed.

Before widespread deployment, validate the following scenarios in a controlled pilot:

- [ ] Healthy physical Windows 10/11 device: Exit 0, no unnecessary repairs.
- [ ] VDI/remote desktop/headless device: no restart solely because monitor instances are unsupported.
- [ ] Winmgmt stopped/Disabled: service running and required dependents verified.
- [ ] Stopped manual-start dependent service: no unnecessary start.
- [ ] Corrupted repository: backup first, backed salvage, verification.
- [ ] Backup failure: salvage exception only under safe conditions; no unbacked reset.
- [ ] Uncertain timeout: Exit 5 and persistent interlock.
- [ ] Rollback with a compatible checkpoint: current-state backup, restore, and functional verification.
- [ ] Actual SCM states of GlobalProtect/OCS and other enterprise WMI-dependent services.
- [ ] DISM source-not-found (0x800F081F) scenario and the organization's repair-source policy. The script may make an additional attempt using `C:\RepairSource\Windows\WinSxS`, if present.

Reinstallation of third-party providers is vendor-specific. Bulk DLL registration, indiscriminate compilation of all MOF files, termination of shared svchost processes, and unplanned system reboots are outside the scope of this tool.

## 12. References

- [Microsoft Winmgmt commands](https://learn.microsoft.com/windows/win32/wmisdk/winmgmt)
- [Microsoft WMI error codes](https://learn.microsoft.com/windows/win32/wmisdk/wmi-error-constants)
- [WmiMonitorID class](https://learn.microsoft.com/windows/win32/wmicoreprov/wmimonitorid)
- [MOF Compiler (mofcomp)](https://learn.microsoft.com/windows/win32/wmisdk/mofcomp)
- [WMI ADAP](https://learn.microsoft.com/windows/win32/wmisdk/wmiadap)
- [Repair a Windows image using DISM](https://learn.microsoft.com/windows-hardware/manufacture/desktop/repair-a-windows-image)
- [WMI Activity 5858 / ResultCode 0x80041032](https://learn.microsoft.com/troubleshoot/windows-client/system-management-components/wmi-activity-event-5858-logged-with-resultcode-0x80041032)

---

CoreIT • WMI Health & Repair • v4.3.0
