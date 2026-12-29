### Summary

Recurring JSM Scheduler Thread Exhaustion Associated with Assets Import Cluster Lock Contention

### Description

**Problem Overview**

On December 29, 2026, JSM Production experienced a disruption to scheduled automation rules and background jobs due to scheduler thread exhaustion across both application nodes. A similar incident was observed on December 27, indicating a recurring issue that requires further root cause investigation.

**Business Impact**

- Scheduled automation rules stopped executing, affecting multiple business teams and downstream integrations.
- Scheduled Assets imports and CMDB synchronization were delayed.
- Outgoing email notifications accumulated in the mail queue.
- Cluster Cache Replication health checks reported failures.
- Event-driven automation rules and general JSM accessibility remained available.

**Technical Findings**

The investigation identified the following:

- All eight Caesium scheduler threads across both JSM nodes were occupied by scheduled Assets import jobs.
- The associated Assets import worker threads were waiting to acquire cluster locks, preventing the scheduler threads from being released.
- Node 2 repeatedly failed to renew and reacquire multiple Assets object type cluster locks due to a mismatch between local lock ownership and database records.
- Four hourly LDAP imports (IDs 74, 763, 764 and 765) experienced abnormal execution durations of approximately 7–9 hours.
- Both incidents exhibited cluster lock renewal failures at approximately 03:06 AM (UTC+8).

**Recovery Actions**

A rolling restart of both JSM application nodes was performed on December 29, restoring scheduler functionality and normal application operations. The accumulated mail queue was manually flushed.

Following the restart, all four LDAP import jobs scheduled at 13:00 completed successfully at the scheduler level, with execution durations ranging from approximately 3 to 12 minutes.

**Vendor Engagement**

Atlassian Support has been engaged, and the case has been escalated for further investigation. Application logs, thread dumps, database query results and cluster lock information have been provided.

Atlassian Support has confirmed that scheduler thread exhaustion was caused by blocked Assets import jobs. However, the underlying cause of the cluster lock ownership inconsistency remains under investigation.

**Further Investigation and Preventive Actions**

- Determine the root cause of cluster lock renewal and reacquisition failures.
- Investigate potential database performance, connectivity and HA-related contributing factors.
- Evaluate staggering LDAP import schedules or disabling parallel Assets imports as a preventive measure.
- Implement proactive monitoring and alerting for cluster lock renewal failures, scheduler inactivity and scheduled automation interruptions.
- Work with Atlassian Support to identify a permanent remediation and prevent recurrence.
