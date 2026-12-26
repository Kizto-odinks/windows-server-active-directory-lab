# Windows Server and Active Directory troubleshooting

**Kizto Odinamkpa** · Essex County College · October 2026

A Windows 11 client could not obtain an IP address even though the DHCP service was running and the scope had **101 addresses available**. I traced the failure to missing DHCP authorization in Active Directory, corrected it and verified a 24-hour client lease.

[See the screenshots](evidence.md#screenshots) · [Read the troubleshooting record](evidence.md) · [Inspect the validation results](validation.csv)

## Lab environment

I built a two-VM environment in VirtualBox for a simulated financial services branch. Windows Server provided Active Directory Domain Services, DNS, DHCP and an IIS file-transfer service. A Windows 11 workstation served as the test client.

```mermaid
flowchart LR
    A["Windows 11 client"] -->|"Lease request"| B["DHCP service"]
    B -->|"Check authorization"| C["Active Directory"]
    A -->|"Resolve internal record"| D["DNS service"]
    A -->|"Upload test file"| E["IIS over FTPS"]
    subgraph S["Windows Server VM"]
        B
        C
        D
        E
    end
```

## How I found the root cause

1. **Checked the network path.** I corrected a VirtualBox network mismatch, then verified reachability with a static address. A packet capture showed that the server saw the client’s DHCP broadcast.
2. **Checked the service.** The scope was active, addresses were available and the service was listening on UDP 67. Client renewal still failed.
3. **Checked authorization.** Audit event 56 showed an authorization failure. Domain discovery and the directory’s DNS service record worked, but `Get-DhcpServerInDC` returned no authorized server.
4. **Applied the fix and retested.** I authorized the DHCP server in Active Directory and restarted the service. The client acquired a lease and resolved the internal DNS record.

![Windows client lease timestamps and issuing DHCP server after authorization](screenshots/04-lease.png)

## Additional checks

| Service | Result |
| --- | --- |
| OpenSSH | A remote session returned the expected domain account. |
| IIS and FTPS | I uploaded a file from WinSCP and verified its contents on the server. |
| Domain account policy | The domain reported a 14-character minimum and a five-attempt lockout threshold. |
| Performance Monitor | CPU and disk counters were recorded in a performance log. |

## Scope

The client lease and DNS lookup established that the tested services worked on the isolated network. I did not verify a Windows 11 domain join or an internet route. The portal name was a DNS test record. I did not deploy a separate portal server.
