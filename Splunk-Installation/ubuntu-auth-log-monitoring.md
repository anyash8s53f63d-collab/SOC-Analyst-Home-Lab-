# Ubuntu Authentication Log Monitoring Using Splunk

## 1. Objective
Configure Splunk to monitor Ubuntu authentication logs and collect security-related events.

## 2. Environment
- Operating System: Ubuntu Linux
- SIEM Tool: Splunk Enterprise
- Log File: `/var/log/auth.log`
- Source Type: `linux_secure`
- Host: `anya-virtual-machine`
- Index: Default

## 3. Configuration Steps
1. Open Splunk Web.
2. Navigate to Settings → Data Inputs.
3. Select Files & Directories.
4. Add `/var/log/auth.log`.
5. Select `linux_secure` as the source type.
6. Configure the host value.
7. Submit the input configuration.

## 4. Verification

Splunk successfully confirmed that the file input was created.

Search Query:

```spl
index=* source="/var/log/auth.log"
```

## 5. Results

- Ubuntu authentication log monitoring configured.
- File monitoring enabled.
- 219 events found during verification.

## 6. Learning Outcomes

- Understanding Linux authentication logs.
- Configuring Splunk data inputs.
- Understanding source types and indexes.
- Performing basic SPL searches.
- Monitoring Linux security events.

## 7. Project Status

Ubuntu authentication log collection: Configured and verified.

Windows log collection: In progress.
