# Device Intelligence: a short offline lab

This walkthrough uses NetDeck AI Free Build 10008 and simulated lab data. You do not need to connect to a real device or enter credentials.

![NetDeck AI Device Intelligence beside the SSH terminal, showing simulated lab data](../branding/workspace.webp)

## 1. Start with the normal case

Get the [public beta](https://github.com/netdeckai/NetDeck-AI/releases/tag/v1.0.0-rc2.1.10008), check the prerequisites and installer hash, then open **Help → Offline Demo**. In **Normal**, pick one observation in Device Intelligence. Locate the captured command output behind it and note what that output cannot establish.

## 2. Compare the failure and recovery

Switch to **Interface failure** and then **Recovery**. For each, note the symptom, the device and interface in scope, and the captured evidence. Historical evidence is not live status; compare observations taken from the same scope and check when each was captured.

## 3. Write a four-line handoff

1. Symptom and scope.
2. Captured evidence and time, if available.
3. What the evidence supports.
4. What still needs a fresh check.

What did you still need to write by hand? Tell us in the [beta feedback thread](https://github.com/netdeckai/NetDeck-AI/issues/1). Keep examples simulated or sanitized: no credentials, raw configurations or customer data.

For evaluation on non-production systems. [Known limitations](../KNOWN_ISSUES.md) · [Report a security issue privately](../SECURITY.md).
