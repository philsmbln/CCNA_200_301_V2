## Basics of Layer 4
- TCP
- UDP
- Comparison of TCP and UDP

## Basics of Layer 4
- Provide transparent of data between end hosts
- Host > router > router > host
- Provide or not provide various services to applications:
    - reliable data transfer
    - error recovery
    - data seqencing
    - flow control
- Provides Layer 4 addressing (port numbers) * not the physical interfaces/ports on network devices
    - Identify the application layer protocol
    - Session Multiplexing // Session is an exchange of data between two or more communicating devices
        - Destination port identifies the application layer protocol
        - Source port is randomly selected by host
    - The following ranges have been designated by IANA
        - Well-known port number: 0-1023
        - Registered port numbers: 1024-49151
        - Ephemeral/private/dynamic port numbers: 49152-65535

## TCP
- Connection oriented protocol
    - two host communication to establish a connection
    - TCP provides reliable communication
        The destination host must ack
        If the segment isn't ack, it is sent again
    - TCP provides seq
        Seq numbers in the TCP header allwos destination
    
### TCP segment header
- Source port and Destination port field // 16 bits or 2 bytes in len
- Seq and Ack number // 32 bits of 4 bytes in len
- ACK, SYN and FIN flags // establish
- Window size field

### Three-Way handshake
- SYN 1 bit server 1 > SYN, ACK 1 and 1 bits server 2 > ACK 1 bit server 1
- Then real data exchange can begin

### TCP four-way Handshake or termination
- FIN 1 bit server 1 > ACK 1 bit server 2 > FIN 1 bit server 2 > ACK 1 bit server 1
- connection is terminated

### TCP Seq/Acl
- > Seq: *10 3-way handshake 
- < Ack + 1 

### TCP Retransmission
- > Seq: 20
- < Ack: 21
- > Seq: 21
- > Seq: 21 // retransmitted
- < Ack: 22

### TCP Flow Control: Window Size
- Ackwoleding every single segment, no matter what size, is inefficient

## UDP
- connectionless
    - just sent
- UDP does not provide reliable communication
    - best effort // if the segment is lost UDP has no mechanism to re-transmit
- UDP does not provide seq
- UDP does not provide flow control
- only 4 fields
- Source and Destination port
- Len and checksum

### Comparing TCP and UDP
- TCP provides more features than UDP, but at the cost of add overhead
- For application req reliable comm TCP is pref
- UDP is for like real-time voice and video
- There are some application that use UDP, but provide reliability etc within the application itself
    like FTP
- Some application use both like DNS

## Port Numbers
- TCP
    FTP 20
    FTP 21
    SSH 23
    Telnet 23
    SMTP 25
    HTTP 80
    POP3 110
    HTTPS 443
- UDP
    DHCP server 67
    DHCP client 68
    TFTP 69
    SNMP agent 161
    SNMP manager 162
    Syslog 514
-TCP and UDP
    DNS