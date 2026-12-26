# Troubleshooting record

[Project overview](README.md) · [Validation results](validation.csv)

The observations below summarize my October 2026 Apex classroom lab. I transcribed the audit descriptions and client lease fields from my captures. Hostnames, hardware identifiers and account details have been omitted.

## Initial symptom

The Windows 11 client assigned itself a link-local address after DHCP renewal timed out. I first checked whether both virtual machines were on the same network. Correcting the VirtualBox configuration restored static connectivity. DHCP renewal continued to fail.

## What narrowed the diagnosis

| Evidence | What it told me |
| --- | --- |
| Active scope with 101 free addresses | The address pool had enough capacity. |
| A process listening on UDP 67 | The service was running. I still needed to confirm it could issue leases. |
| Client broadcast visible in the server network stack | The request reached the server. |
| DHCP audit event 50, “Unreachable Domain” | I needed to check domain discovery and DNS. |
| DHCP audit event 56, “Authorization failure, stopped servicing” | The service had stopped issuing leases because of authorization. |
| Successful domain discovery and DNS SRV resolution, followed by an empty authorization query | The server could locate the domain, but the DHCP server was missing from the authorized list. |

I registered the DHCP server in Active Directory, restarted DHCP and checked the client again. The resulting lease was the most useful test of the repair.

## Client verification

| Field | Observed result |
| --- | --- |
| DHCP enabled | Yes |
| Lease obtained | October 25, 2026, 5:50:47 PM |
| Lease expires | October 26, 2026, 5:50:46 PM |
| DNS | Internal name resolved to the configured address |

The client display shows a lease lasting just under 24 hours, consistent with the configured one-day duration. I subsequently reserved the address.

## Evidence limits

The DHCP failure and authorization query appear in report figures 13 and 14. Figures 4 and 5 show the lease and DNS result. Figures 8 and 9 show the FTPS upload on the client and the file on the server. That test established successful upload. A separate download test was outside the retained evidence.
