# Troubleshooting record

[Project overview](README.md) · [Jump to screenshots](#screenshots) · [Validation results](validation.csv)

The observations below summarize my October 2026 Apex classroom lab. I transcribed the audit descriptions and client lease fields from my captures. The excerpts retain the fictional domain, private addresses and the standard administrator prompt. I excluded hardware identifiers, the domain GUID and the personal client prompt.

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

## Screenshots

### 1. Identify why DHCP stopped issuing leases

**Figure 13.** Events 50 and 56 appear at 13:19:23. Event 50 pointed to domain reachability. Event 56 recorded the reason DHCP stopped servicing clients, which was an authorization failure.

![DHCP audit log showing unreachable domain and authorization failure](screenshots/01-dhcp-audit.png)

### 2. Separate domain discovery from authorization

**Figure 14, first excerpt.** The domain lookup located the lab controller at `10.50.10.10`. This confirmed discovery worked when I ran the check.

![Domain controller lookup returning the lab server](screenshots/02-domain-discovery.png)

**Figure 14, second excerpt.** The SRV query returned the same controller. At the bottom, `Get-DhcpServerInDC` returned directly to the prompt without listing an authorized server. Together with event 56, this narrowed the problem to DHCP authorization.

![DNS SRV answer and empty DHCP authorization query](screenshots/03-dns-and-authorization.png)

### 3. Verify the repair from the client

**Figure 4.** After authorization and a service restart, the client received `10.50.10.100` from `10.50.10.10`. The timestamps show a lease of 23 hours, 59 minutes and 59 seconds. This verifies the outcome from the client side. The screenshot does not show the authorization command itself.

![Client IPv4 address, lease interval and DHCP server](screenshots/04-lease.png)

**Figure 5.** The same server answered the DNS query for `portal.apex.secure` with `10.50.10.15`. This validates name resolution. The test did not check a web service at that address.

![Internal DNS response for the lab portal record](screenshots/05-lookup.png)
