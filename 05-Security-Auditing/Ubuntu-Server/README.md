# Ubuntu Server Security Audit

| Command | Finding |
|---|---|
| `sudo ufw status verbose` | Inactive |
| `getent group sudo` | One explicit member |
| `apt list --upgradable` | Pending updates |
| `sudo ss -tulnp` | Listening sockets inspected; external reachability not established |
| `sudo journalctl -u ssh -n 10 --no-pager` | No SSH records reported |
| `sudo tail -n 10 /var/log/auth.log` | Local authentication records available |

## Assessment
Limited sudo group membership and available authentication logs are positive indicators. Inactive firewall and pending updates require attention.

## Recommendations
Configure UFW with required access rules before enabling it. Apply appropriate updates. Verify automatic update policy with `cat /etc/apt/apt.conf.d/20auto-upgrades`. Review listening sockets and SSH socket activation.

## Limitations
Pending updates do not establish update policy; absent SSH logs do not establish absence of SSH. Sudo group membership is not a complete privilege audit. Remediation remains unverified.
