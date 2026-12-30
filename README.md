# Wireshark traffic analysis

University coursework in a controlled lab environment. I used Wireshark display filters and stream analysis to isolate relevant traffic and reconstruct network behavior from packet captures. The captures are public training samples, not traffic I recorded.

## Traffic overview

![Wireshark protocol hierarchy statistics](protocol-hierarchy.png)

Protocol hierarchy of a 1,106-packet capture: DNS over UDP, and TLS and HTTP over TCP.

## Display filter

![Packet list filtered to DNS queries and responses](dns-filter.png)

The `dns` filter, showing each query next to the address returned.

## Packet detail

![Decoded fields of a DNS response](dns-response.png)

Fields of one DNS response: query name, record type, returned address, time to live and response time.

## Stream analysis

![Followed HTTP stream showing a WebDAV request and response](webdav-stream.png)

A followed HTTP stream from a second capture: a WebDAV `PROPFIND` request for a zip file on a server addressed by IP, and the response giving the file's name, size and content type.

## Tools

Wireshark: protocol hierarchy, display filters, packet details, Follow HTTP Stream.
