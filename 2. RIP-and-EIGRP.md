## RIP and EIGRP
- RIP // Routing Info Protocol
- EIGRP // Enhanced Interior Gateway Routing Protocol

### RIP
- industry standard protocol
- distance vector IGP // routing by rumor logic
- uses hop count as it's metric // meaning one router = one hop
- maximum hop count is 15 // > 15 unreachable
- isn't use on large environments
- RIPv1 and RIPv2 used for IPv4
- RIPng used for IPv6

### RIP Message Types
- Request // neighbors ask their routing table
- Response // send it's routing table to neighbor's
- default it's send it info every 30 secs

### RIPv1
- only advertises classful addreses(Class A, Class B, Class C)
- doesn't support VLSM and CIDR
- doesn't include subnet mask info in advertisements (Response messages)
    10.1.1.0/24 will become 10.0.0.0, so assumed to be /8
    172.16.192.0/18 will become 172.16.0.0, so assumed to be /16
    192.168.1.4/30 will become 192.168.1.0, so assumed to be /24
- messages are broadcast to 255.255.255.255

### RIPv2
- supports VLSM and CIDR
- includes subnet mask info in advertisements
- messages are multicast to 224.0.0.9
- Broadcast are messages delivered to all devices on the local network
- Multicast are delivered only to devices that have joined that specific multicast group

## EIGRP
- show ip route
- D for EIGRP
- AD is 90 and metric cost are large numbers
- 

### Show IP Protocols
- Router ID order of priority:
    Manual config
    Highest IP add on a loopback int
    Highest IP add on physical int


