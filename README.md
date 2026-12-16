# WMI-Health-Repair-v4.3.0-Hybrid
CoreIT WMI Health &amp; Repair v4.3.0 Hybrid - automatic repair; explicit -Rollback for recovery.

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
