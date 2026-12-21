# Splunk SPL Queries for SOC Analysis

## 1. Introduction

Splunk Processing Language (SPL) is used to search, filter, analyse and investigate machine-generated data.

## 2. Search Ubuntu Authentication Logs

```spl
index=* source="/var/log/auth.log"
```

Purpose: Search Ubuntu authentication log events.

## 3. Count Collected Events

```spl
index=* source="/var/log/auth.log"
| stats count
```

Purpose: Count the number of collected authentication events.

Verified result during lab testing: 219 events.

## 4. Display Sample Events

```spl
index=* source="/var/log/auth.log"
| head 5
```

Purpose: Display five matching events for inspection.

## 5. Search Failed Authentication Attempts

```spl
index=* source="/var/log/auth.log" "Failed password"
```

Purpose: Explore failed SSH authentication events.

Note: Results depend on the events actually present in the log.

## 6. Learning Outcomes

- Understanding SPL search syntax.
- Searching Linux authentication logs.
- Counting security events.
- Inspecting authentication activity.
- Learning basic SOC investigation techniques.

## 7. Project Status

Basic SPL queries documented. Further security-event investigations are planned.
