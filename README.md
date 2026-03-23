# Splunk Scripted Input RCE - Proof of Concept Report

> **Author:** Junior Pentester  
> **Assessment Type:** Authorized Security Testing  
> **Target:** Splunk Universal Forwarder deployment on Windows  
> **Status:** Verified during engagement

## Overview

This repository documents a validated security finding identified during an authorized penetration test against a Splunk Universal Forwarder deployment. The issue stems from the ability to deploy a custom Splunk application containing scripted inputs, which resulted in remote code execution (RCE) under the security context of the Splunk service.

In the tested environment, the weakness allowed execution of arbitrary scripts through `inputs.conf` once a malicious app package was placed in the relevant application directory. Successful exploitation resulted in host compromise with the privileges assigned to the Splunk service account, which in the assessed case provided highly privileged access.

## Executive Summary

The Splunk application framework supports scripted inputs through configuration directives in `inputs.conf`. If an attacker is able to write to the application directory, they may be able to deploy a malicious app package that instructs Splunk to execute arbitrary scripts on a recurring interval.

During the assessment, this behavior was abused to achieve:

- Remote code execution on the target host
- Execution of attacker-controlled scripts through a custom Splunk app
- Repeated execution through scripted input scheduling
- Full takeover of the host in the context of the Splunk service account

## Risk Rating

**Critical**

This issue can lead to complete system compromise where the Splunk service runs with elevated privileges.

## Affected Component

- **Product:** Splunk Universal Forwarder / Splunk app deployment model
- **Component:** Scripted inputs via `inputs.conf`
- **Operating System Observed:** Windows

## Technical Background

Splunk supports scripted data inputs using configuration stanzas such as:

```ini
[script://path_to_script]
disabled = 0
interval = 10
sourcetype = custom_label
```

When enabled, Splunk will execute the referenced script at the configured interval. If write access to the application directory is not tightly controlled, an attacker may be able to introduce a custom app containing:

- A `bin` directory with executable scripts
- A `default/inputs.conf` file that registers the scripts
- A packaged archive ready for deployment

## Attack Path Summary

The following high-level attack path was validated during the engagement:

1. A custom Splunk application package was prepared.
2. The package contained a scripted input configuration referencing local script files.
3. The app was placed where Splunk could load it.
4. Splunk processed the app and executed the configured script.
5. Code execution was obtained in the context of the Splunk service.

## App Structure Used in Testing

```text
splunk_app/
├── bin/
│   ├── rev.py
│   ├── run.bat
│   └── run.ps1
└── default/
    └── inputs.conf
```

### File Roles

- **`run.ps1`**: PowerShell payload used during the test
- **`run.bat`**: Wrapper used to launch the PowerShell script on Windows
- **`rev.py`**: Supporting scripted input file included in the package
- **`inputs.conf`**: Configuration file instructing Splunk to execute the scripted inputs

## Proof of Concept Summary

A public proof of concept was adapted during testing and packaged into a deployable Splunk app. After deployment, Splunk executed the configured script on a scheduled interval. This behavior was sufficient to establish remote code execution on the host.

To keep this repository suitable for professional review, the payload itself is intentionally omitted. The purpose of this repository is to document the finding, its impact, and the remediation priorities rather than provide a weaponized implementation.

## Impact

Successful exploitation may allow an attacker to:

- Execute arbitrary commands on the host
- Establish persistence through recurring scripted inputs
- Access sensitive files and application data
- Move laterally depending on account privileges and network reachability
- Fully compromise the host if the Splunk service runs with elevated rights

## Evidence Collected During the Test

The following outcomes were observed during the engagement:

- Malicious Splunk application accepted by the target environment
- Script execution triggered through `inputs.conf`
- Remote code execution achieved on the Windows host
- Access obtained with the privileges of the Splunk service account

## Root Cause

The root cause is a combination of insecure operational conditions:

1. **Excessive trust in scripted inputs** within the application framework
2. **Insufficient access control** on the Splunk app deployment path
3. **Over-privileged service account** running the Splunk service
4. **Lack of application validation or allow-listing** for deployed apps

## Remediation Recommendations

### Immediate Actions

- Restrict write access to the Splunk `etc/apps` directory to administrators only
- Review all deployed apps for unauthorized scripted inputs
- Remove unapproved custom applications from the environment
- Rotate credentials or secrets that may have been exposed on the affected host

### Hardening Measures

- Run the Splunk service under a dedicated low-privilege managed service account
- Disable or tightly control scripted inputs where not operationally required
- Monitor for creation or modification of files under the Splunk app directories
- Implement change control and integrity checks for app deployment
- Alert on suspicious entries in `inputs.conf`, especially `script://` stanzas

### Detection Opportunities

Blue teams should monitor for:

- New or modified files under `Splunk\etc\apps\`
- Unexpected `.bat`, `.ps1`, or `.py` files in app `bin` directories
- Scheduled scripted inputs in `inputs.conf`
- Splunk service launching child processes such as `cmd.exe` or `powershell.exe`

## Suggested Repository Layout

For a polished GitHub project, this repository can be extended with:

```text
Splunk-PoC/
├── README.md
├── docs/
│   └── finding-report.md
├── evidence/
│   └── screenshots-redacted/
└── remediation/
    └── hardening-checklist.md
```

## Professional Notes

- This project should only be used to document findings from **authorized** security testing.
- Do not publish live payloads, customer identifiers, flags, credentials, or unredacted evidence.
- Redact IP addresses, usernames, hostnames, and engagement-specific artifacts before public release.

## Disclaimer

This repository is intended for defensive documentation, reporting, and security awareness in authorized environments only.
