
# Cybersecurity Engineering Portfolio

Welcome to my cybersecurity engineering portfolio.

I am a cybersecurity professional with practical experience in security operations, incident investigation, vulnerability management, endpoint protection, and enterprise network security.

This repository documents hands-on security projects, technical investigations, automation scripts, and security engineering labs.

## Technical Focus

- Security Operations & Incident Response
- SIEM Monitoring & Threat Detection
- Microsoft Defender & Entra ID
- Endpoint Security & PowerShell Automation
- Vulnerability Management
- Cloud Security (Azure & AWS)
- Firewall & Network Security

## Portfolio Projects

| Project | Status |
|---|---|
| PowerShell Security Automation | Planned |
| SIEM Threat Detection & Incident Response | Planned |
| Microsoft Cloud & Identity Security | Planned |
| Network Security Architecture | Planned |

Projects will include technical documentation, configuration examples, testing evidence, and lessons learned.

## Certifications

- CompTIA Security+
- ISC2 Certified in Cybersecurity (CC)
- AWS Certified Cloud Practitioner

Currently preparing for Microsoft SC-500.

## Portfolio Objective

To demonstrate practical security engineering capabilities through independently developed projects, repeatable lab exercises, and documented technical solutions.

All publicly shared projects will use personal lab environments, simulated information, or appropriately sanitised test data.


---

## Initial Security Audit - Test Execution 01

### 1. Test Information

- Test Date: 02 December 2026
- Environment: Personal Windows 11 Pro laptop
- Script: Audit-WindowsSecurity.ps1
- Script Version: 0.1
- Testing Method: Local PowerShell execution
- Test Type: Read-only security configuration assessment

### 2. Objective

To evaluate the initial functionality of a PowerShell-based Windows security auditing tool.

The assessment examines Microsoft Defender, Windows Firewall, Secure Boot, BitLocker, and recorded Windows updates.

### 3. Test Results

| Security Control | Status | Observation |
|---|---|---|
| Microsoft Defender | PASS | Real-time antivirus protection reported enabled |
| Domain Firewall | PASS | Firewall profile enabled |
| Private Firewall | PASS | Firewall profile enabled |
| Public Firewall | PASS | Firewall profile enabled |
| Secure Boot | REVIEW | Secure Boot reported disabled |
| BitLocker | REVIEW | Operating system drive protection reported not enabled |
| Windows Updates | INFO | Latest listed hotfix: KB5132061 |

### 4. Security Findings

#### Finding 01: Secure Boot Disabled

**Status:** Requires validation

**Observation:**
The audit script reported that Secure Boot is disabled.

**Security Implication:**
Secure Boot helps protect the system startup process by verifying trusted boot components. Disabling it can weaken protection against certain boot-level threats.

**Recommended Action:**
Verify the result using Confirm-SecureBootUEFI.

Review the firmware configuration and assess whether Secure Boot should be enabled.

**Remediation Status:** Not started.

#### Finding 02: BitLocker Protection Not Enabled

**Status:** Requires validation

**Observation:**
The audit script reported that operating system drive protection is not enabled.

**Security Implication:**
Without effective full-disk encryption, data may be exposed if a device or storage drive is lost or stolen.

**Recommended Action:**
Verify the encryption and protection state using Get-BitLockerVolume.

Assess whether BitLocker should be enabled after confirming backup and recovery arrangements.

**Remediation Status:** Not started.

### 5. Positive Observations

- Microsoft Defender reported antivirus and real-time protection enabled.
- All three Windows Firewall profiles were enabled.
- The script successfully retrieved a Windows hotfix record.

These observations do not establish overall endpoint compliance.

### 6. Script Limitations

- The Windows Updates check does not establish full patch compliance.
- Microsoft Defender checks require additional context when third-party antivirus is installed.
- Some checks may require administrator privileges.
- The script currently displays results but does not export reports.
- Security findings require independent validation.

### 7. Next Steps

1. Validate Secure Boot status.
2. Validate BitLocker protection status.
3. Investigate discrepancies between script output and system settings.
4. Improve error handling and detection accuracy.
5. Introduce CSV and JSON report exports.
6. Retest the updated script.

### 8. Conclusion

The initial PowerShell security audit executed successfully and returned seven security observations across five assessment categories.

Four checks returned PASS, two returned REVIEW, and one returned INFO.

The REVIEW findings have not yet been independently validated or remediated.

The next development phase will focus on verification, reporting, and improving the reliability of the security checks.


---

## Test Execution 02 - Findings Validation

**Date:** 02 December 2026  
**Environment:** Personal Windows 11 Pro laptop  
**PowerShell Version:** 5.1  
**Purpose:** Independently validate findings from
the initial endpoint security audit.

### Finding 01 - Secure Boot Disabled

**Original Audit Result:** REVIEW

**Verification Command:**
```powershell
Confirm-SecureBootUEFI
```

**Actual Result:**
```text
False
```

**Validation Outcome:** CONFIRMED

**Security Impact:**
Secure Boot is disabled, reducing protection
against certain boot-level threats.

**Recommended Remediation:**
Review UEFI firmware settings and assess
enabling Secure Boot after verifying boot
compatibility and recovery arrangements.

**Remediation Status:** Pending

### Finding 02 - BitLocker Not Enabled

**Original Audit Result:** REVIEW

**Verification Command:**
```powershell
Get-BitLockerVolume -MountPoint C: |
Select-Object MountPoint, VolumeStatus,
ProtectionStatus, EncryptionPercentage
```

**Actual Result:**
```text
MountPoint: C:
VolumeStatus: FullyDecrypted
ProtectionStatus: Off
EncryptionPercentage: 0
```

**Validation Outcome:** CONFIRMED

**Security Impact:**
The operating system drive is not encrypted,
increasing exposure to offline data access
if the device or drive is stolen.

**Recommended Remediation:**
Assess enabling BitLocker after backing up
important data and establishing secure
recovery-key storage.

**Remediation Status:** Pending

### Validation Summary

- Findings investigated: 2
- Confirmed findings: 2
- False positives identified: 0
- Remediation actions performed: 0

### Lessons Learned

The initial PowerShell audit successfully
identified two security configuration issues.

Independent verification confirmed both
findings before any remediation activity.

This demonstrates the importance of validating
automated security results before making
configuration changes.

### Next Development Phase

- Improve audit result classifications
- Add remediation recommendations
- Implement CSV and JSON reporting
- Retest against known configurations
