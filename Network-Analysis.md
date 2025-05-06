# Network Communications Analysis

## C2 Server Communications

The primary command and control server was identified as 10.0.29.82, with the following details:
- Protocol: HTTPS (port 443)
- Connection type: Encrypted
- Connection frequency: Regular beacons

## Network Indicators

### IP Addresses
- C2 Server: 10.0.29.82
- Local endpoint: 10.0.28.194:49897

### Connection Types
- TCP connections in ESTABLISHED state to the C2 server
- Multiple TCP connections in TIME_WAIT state
- Additional connections to external resources (including Google User Content)

### Ports
- Primary C2 communication on port 443 (HTTPS)
- Local ephemeral ports in the 49xxx range

## Behavioral Patterns

The network communication demonstrated several patterns characteristic of command and control frameworks:
- Regular beaconing to maintain persistence
- Short-lived connections for command execution
- Encrypted traffic to evade detection
- Multiple simultaneous connections

## Network Traffic Analysis

The `netstat` command output revealed:
- Multiple established connections to the C2 server
- Numerous TIME_WAIT connections indicating regular communication
- Connection to 10.0.29.82:80 for command and control
- Additional connections to external domains

### Network Forensic Analysis

The LimaCharlie EDR platform provided detailed network connection information:
- Connection establishment timestamps
- Protocol details
- Session duration
- Data transfer metrics

## Evasion Techniques

The Sliver implant employed several evasion techniques:
- HTTPS encryption to hide command content
- Variable beacon timing
- Multiple connection channels

## Detection Opportunities

Network-based detection opportunities include:
- Unusual outbound HTTPS connections
- Regular beaconing patterns
- Multiple connections to uncommon IP addresses
- High volume of TIME_WAIT connections