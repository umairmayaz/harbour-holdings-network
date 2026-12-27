# Harbour Holdings: securing a small company network

A Cisco Packet Tracer lab. Harbour Holdings is a **fictional** small property company.

## The problem

The company ran one flat network, so a visitor could reach the server that holds finance records. It also wanted to launch a public website safely.

This is a guest PC reaching the finance server before any access rules:

![Before: guest reaches finance server](screenshots/00-before-guest-reaches-finance.png)

## The design

![Network topology](topology.png)

`ISP router -> ASA 5506-X firewall -> Catalyst 3650 (routing) -> 2 access switches`, with the web server in a DMZ.

| VLAN | Name | Subnet | Gateway | Access |
|---|---|---|---|---|
| 10 | Staff | 10.10.10.0/26 | .1 | Internet, DNS, file server, website |
| 20 | Finance | 10.10.20.0/28 | .1 | Internet, DNS, finance server, website |
| 30 | IT | 10.10.30.0/28 | .1 | Administers the network |
| 40 | Servers | 10.10.40.0/28 | .1 | File, finance and DNS servers |
| 50 | Guest | 10.10.50.0/25 | .1 | Internet, DNS, website |
| 60 | IoT | 10.10.60.0/26 | .1 | Camera, door and IoT server; managed from the admin PC |
| 99 | Management | 10.10.99.0/28 | .1 | Switch management |
| - | DMZ | 10.10.100.0/29 | .1 (firewall) | Public web server |

| Link | Subnet |
|---|---|
| Core to firewall | 10.10.254.0/30 |
| Firewall to ISP | 203.0.113.0/30 |

## What I configured

- **Segmentation:** VLANs, 802.1Q trunks, inter-VLAN routing and DHCP
- **Access control:** extended ACLs on the Staff, Finance, Guest and IoT VLANs
- **Firewall:** inside, outside and DMZ zones, dynamic NAT for users, static NAT for the website (203.0.113.10)
- **Services:** DNS, web server, Wi-Fi with WPA2, IoT registration server
- **Hardening:** SSH only from the IT subnet, port security on wired device ports, DHCP snooping, unused ports shut

Example, the guest rules:

```
ip access-list extended GUEST-IN
 permit udp any any eq bootps
 permit udp any host 10.10.40.4 eq domain
 permit tcp any host 10.10.100.2 eq www
 deny ip any 10.10.0.0 0.0.255.255
 permit ip any any
```

## Testing

Full table: [test-results.md](test-results.md)

**Guest blocked from finance**

![Guest blocked](screenshots/01-guest-blocked-from-finance.png)

**Outside visitor can load the website**

![Visitor loads website](screenshots/12-visitor-loads-website.png)

**...but cannot ping it**

![Visitor ping blocked](screenshots/13-visitor-ping-blocked.png)

**Admin PC sees the IoT devices**

![IoT devices](screenshots/09-admin-sees-iot-devices.png)

**SSH from a staff PC is refused**

![Staff SSH blocked](screenshots/08-staff-ssh-blocked.png)

## Problems I solved

- **Internal users could ping the web server but not load it.** The same page loaded on the server itself and from outside. I added a DMZ rule allowing replies from port 80.
- **A Wi-Fi guest could reach the finance server.** The ACLs existed but were no longer applied to the VLANs. I re-applied them and retested.
- **The IoT page timed out.** The admin PC had the wrong address, and the IoT rules only allow replies to 10.10.30.2.

## Limitations

- In this Packet Tracer file, the ACL assignments on the core switch and the enabled state of the firewall ports may not survive a restart. Run the commands below after opening it.
- The DMZ reply rule matches on source port, so a compromised web server could abuse it. A stateful firewall should not need it.
- The admin PC is trusted by IP address alone, which can be spoofed.
- The server VLAN has no ACL of its own.
- There is no intrusion detection or central logging.

### After opening the file

Core switch:
```
configure terminal
interface vlan 10
 ip access-group STAFF-IN in
interface vlan 20
 ip access-group FINANCE-IN in
interface vlan 50
 ip access-group GUEST-IN in
interface vlan 60
 ip access-group IOT-IN in
end
```

Firewall:
```
configure terminal
interface g1/1
 no shutdown
interface g1/2
 no shutdown
interface g1/3
 no shutdown
end
```

