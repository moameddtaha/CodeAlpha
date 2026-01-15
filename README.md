# Basic network sniffer

This Python script is a simple network traffic analyzer that listens to network packets using raw sockets. It extracts information from Ethernet frames, IPv4 packets, ICMP, TCP, and UDP segments and prints the details to the console.

## Features

    Captures and analyzes network traffic in real-time.
    Extracts Ethernet frame information including MAC addresses and protocols.
    Parses IPv4 packets to display source and destination IP addresses, TTL, and protocol.
    Handles ICMP packets, TCP segments, and UDP segments, printing relevant information.
    Offers a user-friendly command-line interface with clear formatting.

## Usage

1. Clone the repository:

```bash
git clone https://github.com/moameddtaha/basic_network_sniffer
```

2. Run the script:

```bash
python3 basicNetworkSniffer.py
```

3. Watch as the script prints network traffic details to the console in real-time.

## Demo Video

<video width="640" height="480" controls>
  <source src="Code Recording.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>
