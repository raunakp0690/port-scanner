
# Port Scanner

A multi-threaded TCP port scanner built in Python to understand how
network reconnaissance actually works under the hood — sockets, the
TCP three-way handshake, concurrency, and basic service fingerprinting.

## What it does

- Scans a target host across a range or list of ports
- Uses multi-threading so scanning 1000+ ports takes seconds, not minutes
- Identifies common services by port number (SSH, HTTP, FTP, etc.)
- Optionally grabs service **banners** — the text a service sends back
  on connect, which can reveal software name/version (useful for
  identifying outdated, vulnerable software)

## How it works

1. **Resolve** the target hostname to an IP via `socket.gethostbyname`.
2. **Parse** the requested ports into a list (supports `80`, `1-1024`,
   `22,80,443`).
3. **Queue + threads**: ports are pushed onto a `Queue`; a pool of
   worker threads pulls from it concurrently, each attempting a TCP
   `connect_ex()` to `(target, port)`.
   - `connect_ex` returns `0` on success — meaning the TCP handshake
     completed and something is listening on that port.
   - Anything else (timeout, refused, unreachable) means the port is
     closed or filtered.
4. **Banner grab (optional)**: on an open port, the script reads
   whatever bytes the service sends first. If nothing arrives (common
   for HTTP), it sends a minimal `HEAD / HTTP/1.1` request to provoke
   a response.
5. **Report**: all open ports + any banners are printed at the end with
   total scan time.

## Usage

```bash
# Scan default range (1-1024) on localhost
python port_scanner.py -t 127.0.0.1

# Scan a specific range with banner grabbing
python port_scanner.py -t scanme.nmap.org -p 1-1000 --banner

# Scan specific ports only
python port_scanner.py -t 192.168.1.1 -p 22,80,443

# Tune speed / accuracy
python port_scanner.py -t 127.0.0.1 -p 1-65535 --threads 200 --timeout 0.3
```

## Example output

```
Scanning scanme.nmap.org (45.33.32.156)
Ports: 1-1000  |  Threads: 100  |  Timeout: 0.5s

[+] Port 22    OPEN   (SSH)  -> SSH-2.0-OpenSSH_6.6.1p1 Ubuntu-2ubuntu2.13
[+] Port 80    OPEN   (HTTP) -> HTTP/1.1 200 OK

Scan complete in 1.84s — 2 open port(s) found.
Open ports: [22, 80]
```

## What I learned building this

- Why `connect()` vs `connect_ex()` matters for scanning (the latter
  doesn't raise an exception on failure, which made the threaded loop
  much cleaner).
- Why threading — not multiprocessing — is the right tool here: the
  bottleneck is waiting on network I/O, not CPU, so threads can run
  hundreds of scans "in parallel" without much overhead.
- The trade-off between `timeout` value and scan accuracy: too short
  and slow-but-open ports get misreported as closed; too long and a
  full scan takes forever.
- Why banner grabbing is a real-world recon technique — outdated
  service banners (e.g. an old OpenSSH version) are often the first
  thing an attacker — or a defender doing an audit — looks for.

## Responsible use

This tool only performs **TCP connect scans** against hosts I own or
am explicitly authorized to test (e.g. `scanme.nmap.org`, Nmap's
official public test target, or my own machine/VMs). Scanning systems
without permission is illegal in most jurisdictions, including under
India's IT Act, 2000.

## Possible extensions

- Add UDP scanning support
- Add OS fingerprinting via TTL/window size analysis
- Export results to JSON/CSV for reporting
- Add a `--stealth` SYN-scan mode using raw sockets (requires root)
  
