# KQL Suspicious Sign-In Investigation

In this project, I used Kusto Query Language (KQL) in Azure Data Explorer to investigate a simulated case of suspected account compromise. I identified repeated failed sign-ins, compared source IP and device details, and reviewed file activity to assess the potential impact of a payroll spreadsheet download.

## 1. Detect repeated failed sign-ins

I used KQL to flag accounts with at least three failed sign-ins in the simulated dataset. Jamie’s account met that threshold, with three failures within 90 seconds.

![KQL results showing three failed sign-ins for Jamie’s account](./01-failed-sign-in-detection.png)

## 2. Investigate the sign-in timeline

At 14:04, Jamie’s account signed in successfully from `198.51.100.42`, the same IP as all three failed attempts, 90 seconds after the last failure. The device was listed as `Unknown`. The earlier successful sign-in at 13:45 came from `192.0.2.25` and was labeled `Work laptop`.

![Jamie’s sign-in timeline showing results, source IPs, and device details](./02-sign-in-timeline.png)

## 3. Assess potential impact

The file activity log showed that Jamie’s account viewed `Employee Handbook.pdf` at 14:05 and downloaded `Payroll Summary.xlsx` at 14:06. The sample showed no recorded edits to the spreadsheet. Whether any payroll figures changed remained unverified.

![File activity showing the handbook view and payroll spreadsheet download](./datetime_Jamie.png)

## Conclusion

This lab showed me how to connect sign-in and file activity logs to assess the potential impact of a suspicious sign-in. In a real incident, I’d verify the sign-in with the account owner through a trusted channel. If they didn’t recognize it, I’d escalate the case and request that the response team temporarily block sign-ins and revoke active sessions. I’d also ask the responder to check the spreadsheet’s version history for changes.
