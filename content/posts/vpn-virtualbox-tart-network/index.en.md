+++
title = "From an SSH Disconnect: Exploring VPNs, Virtual Machine NAT, and SOCKS5 Proxies"
date = "2026-12-25"
slug = "vpn-virtualbox-tart-network"
translationKey = "vpn-virtualbox-tart-network"
description = "Experiments with VPN connectivity on Windows, VirtualBox, and Tart, examining the roles of NAT, Host-Only networks, ICS, and SOCKS5 proxies."
tags = ["VPN", "VirtualBox", "Tart", "SOCKS5", "Networking"]
draft = false
+++

My development environment changed recently: the company began requiring VPN software to access internal resources. What seemed like installing one extra client unexpectedly left me unable to reach even my local virtual machine.

From the initial SSH disconnect, through an accidental discovery that a phone proxy still worked, to an insight from a colleague using a Mac and Tart, I gradually developed a deeper understanding of the relationships between VPNs, virtual networks, gateways, and application-layer proxies.

This article records that exploration. All addresses shown are examples from a lab environment. Access to corporate networks should follow the organization's authorization requirements and security policies.

## 1. Connecting a VPN disrupted my development environment

My everyday development setup is Windows 11, VirtualBox, and CentOS 7.

Windows runs my IDE, browser, and other desktop applications, while CentOS 7 provides a Linux development environment that I have used for a long time. I SSH directly into the VM over VirtualBox's Host-Only network to compile, debug, and run programs on Linux.

The original architecture was straightforward:

```text
Windows 11                          CentOS 7
192.168.56.1  ── Host-Only ──────>  192.168.56.101:22
             SSH / VS Code
```

Normally, I would simply run:

```bash
ssh root@192.168.56.101
```

One day, the company began requiring VPN software whenever we accessed internal resources.

With that VPN running, only corporate internal resources were accessible. Direct access to the public Internet failed, including Baidu. More surprisingly, my previously accessible local VM also became unreachable:

```text
ping 192.168.56.101     Request timed out
ssh 192.168.56.101      Not working normally
```

The VPN was clearly affecting more than traffic destined for the corporate network. It was also affecting my everyday development environment.

My first question was: why would a VPN affect access to a virtual machine running on my own computer?

### 1.1 The routing table showed that the VM had not disappeared

Checking the route to the VM on Windows showed that the system still selected the VirtualBox Host-Only adapter:

```text
DestinationPrefix : 192.168.56.0/24
SourceAddress     : 192.168.56.1
InterfaceAlias    : Ethernet 2
NextHop           : 0.0.0.0
```

The ARP neighbor table also resolved the VM's MAC address correctly.

More interestingly, when testing an HTTP service on CentOS, the TCP three-way handshake could complete, but the connection was aborted when the actual HTTP request was sent. A packet capture on CentOS showed:

```text
Win11  -> CentOS   SYN
CentOS -> Win11    SYN, ACK
Win11  -> CentOS   ACK
Win11  -> CentOS   RST, ACK
```

This reveals an important distinction:

**A correct route does not guarantee that traffic is permitted. A successful TCP connection does not guarantee that application data can flow.**

A VPN or security client does not necessarily work only by changing the default route. It may also enforce more detailed access controls along the operating system's network processing path.

### 1.2 Why did SSH work through VirtualBox port forwarding?

Later, I found that this VPN did not show the same restrictions for access to the local loopback address, `127.0.0.1`.

I therefore used VirtualBox NAT port forwarding to map local port 2222 on the host to the VM's SSH service. Instead of connecting directly to the VM, the SSH client connected to a local port on the host:

```text
SSH client
    │
    ▼
Win11 127.0.0.1:2222
    │
    ▼
VirtualBox NAT port forwarding
    │
    ▼
CentOS 7 SSH service :22
```

The original SSH connection targeted the VM's Host-Only IP directly. With port forwarding, the SSH client on Windows connects to the local loopback address, and VirtualBox's NAT functionality handles communication on the VM side.

These are different connection paths, so the security client's handling can also differ. In practice, my SSH access did recover.

> The CentOS Host-Only address was still 192.168.56.101. The guest address for a VirtualBox NAT forwarding rule must be determined from the NAT adapter's actual configuration. An arbitrary Host-Only address cannot simply be assumed to be a valid target for standard NAT forwarding.

This did not solve Windows' inability to access ordinary public websites, but at least I could still enter my existing Linux development environment and keep coding while the VPN was connected.

## 2. An experiment with two network adapters revealed another behavior

Later, I needed an independent way to access the public Internet. Since the corporate network had its own outbound access policies, I experimented with both a wired connection and a phone hotspot.

Windows kept its wired connection while also connecting to an iPhone hotspot over Wi-Fi. Shadowrocket on the phone shared a SOCKS5 proxy, and a proxy extension in Edge directed browser traffic to it.

The topology at the time was roughly:

```text
                    ┌── Ethernet ── Corporate network
Windows 11 ─────────┤
                    └── Wi-Fi ── iPhone hotspot
                                     │
                                     └── SOCKS5 proxy service
```

This revealed a second interesting behavior:

- With the VPN connected, Edge could not access Baidu directly.
- With the phone proxy enabled, Edge could still access Baidu.
- Even after unplugging the Ethernet cable and using only the phone hotspot, direct access failed while the VPN was connected, but proxied requests succeeded.

This rules out an overly simple explanation: having two physical network adapters does not automatically mean that a VPN filters only one of them.

### 2.1 SOCKS5 also uses TCP

For an HTTPS request, SOCKS5 is not a transport mechanism that replaces TCP. It is an application-layer proxy protocol running over TCP connections. SOCKS5 also defines UDP ASSOCIATE.

Windows establishes different connections for direct access and proxied access:

```text
Direct access:

Edge ─── TCP ───> Destination website :443

Through a proxy:

Edge ─── TCP ───> Phone SOCKS5 service
                          │
                          └── TCP ───> Destination website :443
```

In proxy mode, Edge first connects to the proxy server and sends a SOCKS5 CONNECT request specifying the destination address and port. The proxy server establishes the second TCP connection.

Besides running the proxy, the phone also provides DHCP, the default gateway, and network sharing for its hotspot.

This experiment does not prove that VPNs inherently permit SOCKS5, nor does it prove that the connection to the phone proxy avoided security policy checks. It establishes only that direct and proxied connections had different reachability in that particular environment.

## 3. A colleague with a Mac prompted me to investigate Tart

What really encouraged me to investigate further was a newly hired colleague.

He used a Mac and ran a macOS VM with Tart. In his experimental environment, the Mac host could still reach the VM's private IP even when VPN software was running inside the VM.

This differed from what I had observed with VirtualBox.

I asked him to check the host and guest network interfaces, IP addresses, and routes.

### 3.1 What does Tart's default NAT network look like?

The macOS host had this virtual network interface:

```text
bridge100: 192.168.64.1/24
```

Inside the Tart VM, there was:

```text
en0: 192.168.64.3/24
```

The host's route to the VM pointed to bridge100:

```text
192.168.64.3 dev bridge100 src 192.168.64.1
```

The host could ping the VM directly. Yet after enabling the VPN inside the VM, the guest could no longer ping its own address, 192.168.64.3.

This meant Tart was not mysteriously translating the host-visible address, 192.168.64.3, into a different address inside the VM. That address really existed on the guest's en0 interface.

Tart's default NAT mode uses the virtual networking provided by Apple's Virtualization.framework. The host and guest can communicate directly on the same private network, while the guest can also reach external networks through the host's NAT.

```text
macOS host                   Tart VM
bridge100                    en0
192.168.64.1  <------------> 192.168.64.3
      │
      └── NAT / Internet
```

### 3.2 How do VirtualBox NAT and Host-Only networking differ?

Ordinary VirtualBox NAT and Host-Only networking generally serve different roles:

| Network mode | Guest access to the public Internet | Host access directly to the guest IP |
|---|---|---|
| Ordinary VirtualBox NAT | Supported | Not supported by default; usually requires port forwarding |
| VirtualBox Host-Only | No Internet gateway by default | Supported |
| Tart default NAT | Supported | Supported in the experiment above |

In other words, in Tart's default networking model, the host acts both as a participant in the virtual network and as its gateway. In VirtualBox, these capabilities are generally provided by different networking modes.

I began wondering whether I could build a virtual network on Windows with similar functionality.

## 4. Inspired by Tart: Host-Only networking with Windows ICS

Windows includes Internet Connection Sharing, or ICS, which can provide address assignment, DNS forwarding, and NAT-based network sharing for a selected private network.

I created a separate Host-Only network in VirtualBox, preserved my existing CentOS development VM and its network configuration, and used another VM running Ubuntu 22.04 Desktop for the experiment.

Ubuntu had two network interfaces:

- enp0s3: VirtualBox NAT, providing its existing default outbound connectivity.
- enp0s8: a separate Host-Only network with network sharing provided by Windows ICS.

The addresses and roles were:

| Component | IP address | Role |
|---|---|---|
| Windows 11 ICS adapter | 192.168.137.1 | Gateway for the virtual LAN |
| Ubuntu enp0s8 | 192.168.137.68 | Direct communication with the host |
| Ubuntu enp0s3 | 10.0.2.15 | VirtualBox NAT outbound connection |

Windows was now more than an ordinary device on the Host-Only network: it also provided gateway functionality for that virtual network.

```text
               Windows 11
                   │
    ┌──────────────┴──────────────┐
    │                             │
VirtualBox NAT              Host-Only + ICS
    │                       192.168.137.1
    │                             │
enp0s3 10.0.2.15       enp0s8 192.168.137.68
    └──────────────┬──────────────┘
                   │
              Ubuntu 22.04
```

Functionally, this was closer to Tart, although it did not replicate Tart's underlying networking implementation.

### 4.1 Why did ICS change the experimental results?

With ordinary Host-Only networking, TCP SYN packets from other VMs could reach Ubuntu after its VPN was enabled. Connections had even entered SYN-RECV, but SYN-ACK packets did not leave the interface promptly. In the Linux firewall rules observed at the time, the security client used NFQUEUE to send some outgoing packets to user space for processing.

After switching to Host-Only networking with ICS, I observed behavior similar to my Mac colleague's:

- With the VPN enabled inside Ubuntu, pinging its own address, 192.168.137.68, failed from within Ubuntu.
- Pinging 192.168.137.68 from the Windows 11 host succeeded.

Pinging a machine's own address typically uses Linux's local routing path. It does not need to traverse a real virtual network interface in the same way as an external request. The two pings therefore differ in direction, source, and processing path.

Also, ICS is not a router required for IP communication between the host and a guest on the same subnet. They can already communicate directly over a Host-Only network. Adding ICS changed several conditions, including the subnet, DHCP, gateway, and available outbound paths.

My hypothesis was that the VPN software might apply different policies depending on the network environment, interface, gateway, or address range. However, because the experiment changed several variables simultaneously, differences in connectivity alone could not identify which rule it actually used.

**Being able to access a local link does not mean that the security client did not inspect it, and it certainly does not establish that ICS can generally alter VPN access controls.**

## 5. Taking it further: can internal access be separated from everyday development?

At this point, I realized the original problem was about more than an SSH disconnect. Two different purposes were sharing the host's single networking environment:

- Everyday development, browsing, and access to my existing CentOS VM.
- Access to internal resources through corporate VPN software.

### 5.1 The difficulty during production troubleshooting

When troubleshooting production issues, I often need to log in to internal company machines to inspect processes, analyze network connections, or investigate abnormal CPU and memory usage. Some Linux commands are unfamiliar or rarely used, so I need to look up their options on Baidu.

But with the VPN connected, direct public Internet access was unavailable. A simple lookup often turned into this sequence:

1. Connect the VPN and log in to an internal machine to investigate a production issue.
2. Encounter an unfamiliar Linux command and need to consult documentation.
3. Disconnect the VPN and search Baidu for the command and its options.
4. Reconnect the VPN, log back in to the internal machine, and resume troubleshooting.
5. Repeat the process for the next question.

The lookup itself might take only a few dozen seconds, but repeatedly disconnecting and reconnecting the VPN, then restoring SSH sessions, interrupted my train of thought. This was especially cumbersome during complex production incidents and made troubleshooting less efficient.

Rather than continually changing the host's global network configuration, I wanted to separate the network requirements of these two groups of applications.

### 5.2 Separate internal access from public Internet access

I therefore designed another architecture: retain the existing CentOS development environment and place clients that require corporate network access in a separate Ubuntu VM. Where the organization permits it, Windows applications supporting SOCKS5 can use this VM to access approved services, while ordinary applications continue to use Windows' own network.

```text
                             Windows 11
                                 │
          ┌──────────────────────┼──────────────────────┐
          │                      │                      │
  Public Internet         Existing Linux         Approved corporate
      access               development              applications
          │                      │                      │
 Windows networking          CentOS 7             Application proxy
                                                        │
                                              Separate Ubuntu VM
                                                        │
                                              VPN software/policy
                                                        │
                                              Authorized intranet
```

I tested 3proxy, a lightweight SOCKS5 proxy, inside Ubuntu. It accepts application-layer connection requests, while the actual outbound path remains governed by Ubuntu's routes and network security policies.

The experiment confirmed that the SOCKS5 service inside Ubuntu could reach a public test website and that Windows could reach the proxy service through the virtual network. Whether a particular corporate application works correctly, and whether all of its traffic follows the intended path, must be verified for that application individually. A single HTTP request cannot establish either conclusion.

### 5.3 The practical benefit: fewer VPN switches during production troubleshooting

This architecture addressed the workflow problem where enabling the VPN on Windows 11 allowed internal access but prevented direct access to public documentation. The corporate VPN environment and Windows 11's everyday networking environment became independent.

In approved use cases, I could maintain my connection to an internal machine while using the Windows 11 browser to search Baidu for unfamiliar Linux commands, options, and technical references during the investigation.

Previously, I had to disconnect the VPN, look up documentation, reconnect the VPN, and resume troubleshooting. Now, looking up a command no longer required interrupting the internal investigation. This preserved my existing development habits and improved production troubleshooting efficiency.

The purpose of this design is to separate network environments and application responsibilities. A proxy does not replace corporate authorization. Deployment in a production or office environment should receive explicit approval, restrict the proxy's permitted destinations and clients, and retain authentication and auditing capabilities.

## 6. Conclusion

What began as an attempt to fix a local SSH connection problem became an exploration of virtual networking and application-layer proxies.

My main conclusions were:

1. **Routing, TCP connection establishment, and application access are three different checks.** Success at one layer does not establish that the others work.
2. **Loopback and virtual-network connections follow different paths.** VirtualBox port forwarding changes both the destination used by the host application and the forwarding path.
3. **A proxy is neither a VPN nor a gateway.** A SOCKS5 proxy typically establishes two connections, while a gateway forwards traffic at the network layer. One device can perform both roles, or the roles can be separated.
4. **Different virtualization platforms implement different networking models, even when they all call a mode NAT.** Ordinary VirtualBox NAT, Host-Only networking with ICS, and Tart's default NAT provide different forms of host-to-guest connectivity.
5. **An observed result does not establish a root cause.** Explaining a security client's internal policies requires further evidence or support from its official implementation.

For me, the most valuable outcome was an approach to analyzing this class of problem: first identify who establishes each connection, which interface it traverses, and who forwards it; then use routes and packet captures to determine which layer is responsible.
