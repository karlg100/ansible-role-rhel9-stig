# RHEL 9 STIG idempotence fixes

The `fix/rhel9-stig-idempotence` branch combines seven focused remediation fixes. Each fix is also available on an individual role branch for review or testing.

| Fix | Role branch | Source |
|---|---|---|
| Rsyslog configuration | `fix/rsyslog-idempotence` | [source branch](https://github.com/karlg100/content/tree/fix/rsyslog-idempotence) / [upstream PR](https://github.com/ComplianceAsCode/content/pull/15463) |
| Promiscuous-mode remediation | `fix/network-sniffer-idempotence` | [source branch](https://github.com/karlg100/content/tree/fix/network-sniffer-idempotence) / [upstream PR](https://github.com/ComplianceAsCode/content/pull/15464) |
| Rootfiles configuration | `fix/rootfiles-idempotence` | [source branch](https://github.com/karlg100/content/tree/fix/rootfiles-idempotence) / [upstream PR](https://github.com/ComplianceAsCode/content/pull/15465) |
| Audit immutable-marker ordering | `fix/audit-immutable-ordering` | [source branch](https://github.com/karlg100/content/tree/fix/audit-immutable-ordering) / [upstream PR](https://github.com/ComplianceAsCode/content/pull/15466) |
| pcscd socket activation | `fix/pcscd-socket-idempotence` | [source branch](https://github.com/karlg100/content/tree/fix/pcscd-socket-idempotence) |
| Cron package metadata | `fix/cron-permissions-idempotence` | [source branch](https://github.com/karlg100/content/tree/fix/cron-permissions-idempotence) |
| Audit failure-mode directives | `fix/audit-failure-mode-idempotence` | [source branch](https://github.com/karlg100/content/tree/fix/audit-failure-mode-idempotence) |

## Source and generation

The shared remediation fixes are merged on [karlg100/content:fix/rhel9-stig-idempotence](https://github.com/karlg100/content/tree/fix/rhel9-stig-idempotence), source commit `6136dd6910a867c2e358a09787d5fe0f7d3a7b82`, based on upstream content `942ca145100fcd0ac952e8899d1ecbee5ea6a4ac`.

The baseline, each individual fix, and the combined source were independently built for the RHEL 9 STIG profile with the ComplianceAsCode playbook-to-role converter. Only the baseline-to-fixed generated task delta is applied to published role `5767fd9573bb87b7a21542a9e5f5f16963805b8b`. This preserves unrelated role content, defaults, control identifiers, and profile selection. The merged role tasks match the independently generated combined delta.

## Intended behavior

Correct configuration is retained on repeated runs. Real drift still triggers repair: socket activation is enabled, RPM ownership/modes are restored when needed, and audit failure directives are corrected for value, uniqueness, placement, and permissions. These changes do not disable the affected controls or hide all change reporting.

Full-profile VM execution, reboot behavior, and compliance scanning still require CI validation of this branch.
