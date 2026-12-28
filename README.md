# mp2.py: TCP and UDP Port Scanner

`mp2.py` checks which TCP or UDP ports are open on one or more IPv4 addresses. It then shows the service name, the banner and a possible operating system.

## Features

- Accepts a hostname, an IP address, an IP range or a network
- Scans the Nmap top 1000 TCP ports by default
- Scans UDP ports 53 (DNS) and 161 (SNMP) by default
- Accepts a single port or a port range
- Shows the service name and banner of each open port
- Guesses the operating system from the banners, or from a ping reply

## Requirements

- Python 3.10 or newer. It was tested with Python 3.14 on Windows 11.
- No other packages are needed.

## How to run

Open a terminal in this folder and run:

```
python mp2.py
```

The program asks four questions. Press Enter to accept a default.

| Question | What to type | Default |
|---|---|---|
| Protocol | `TCP` or `UDP` | `TCP` |
| Threads | How many ports to check at the same time | `500` |
| Target | See the table below | None |
| Port or range | `80` or `90-10000` | Top 1000 ports for TCP, 53 and 161 for UDP |

These are the accepted targets:

| Target | Example |
|---|---|
| Hostname | `pleni.upd.edu.ph` |
| IP address | `202.92.128.181` |
| IP range | `202.92.128.1-254` |
| Network | `202.92.128.0/24` |

One run scans either TCP or UDP. To check both, run the program twice. Press Ctrl+C to stop a scan.

## Saving the results to a file

In PowerShell, give the answers first and then send the output to a file:

```powershell
"TCP", "", "202.92.128.60", "80" | python mp2.py > tcp_results.txt
"UDP", "", "202.92.128.181", "" | python mp2.py > udp_results.txt
```

The answers are the protocol, threads, target and port. An empty `""` accepts the default.

## Reading the output

Results appear first as each port is checked. This is a UDP scan:

```
  [OPEN] Port 53/UDP DOMAIN
         Response: DNS server replied with 160 bytes
  [NO REPLY] Port 161/UDP
```

- `[OPEN]` means the port accepted a TCP connection or answered a UDP message.
- `[NO REPLY]` appears for UDP only. The port may be closed, blocked by a firewall, or open but silent.

Each address then has its own report. This is a TCP scan:

```
=================================================================
  SCAN REPORT
=================================================================
  Target Input : 202.92.128.60
  Resolved IP  : 202.92.128.60
  Protocol     : TCP
  Open Ports   : 1 found
  OS hint      : Unknown
=================================================================

  PORT     SERVICE                                       BANNER
  ------------------------------------------------------------------------------
  80       HTTP                                          HTTP/1.0 200 OK
```

- **SERVICE** is the usual service for that port number. It is not proof of what is really running.
- **BANNER** shows the first line of the reply. The full banner (up to 200 characters) is printed above the report.
- **OS hint** is a guess based on words in the banners, such as `ubuntu` or `microsoft-iis`. If no banner names an operating system, the guess comes from a ping reply. See [how the OS is guessed](#ping_os-how-the-os-is-guessed).

## How the code works

This section follows `mp2.py` from top to bottom, except for the two functions that build UDP messages. They are explained after `scan_port`, which uses them. `main` runs the program and calls the other functions:

```text
main
|-- parse_targets      turns the target into a list of addresses
|-- parse_range        turns the ports into a range of numbers
|-- for every address:
|   |-- ping_os        sends one ping
|   `-- scan_port      runs once for every port
|       |-- build_packet        builds the message for UDP port 53
|       `-- build_snmp_packet   builds the message for UDP port 161
`-- print_report       prints one report per address
```

| Function | Purpose |
|---|---|
| `build_packet` | Builds the DNS message for UDP port 53 |
| `build_snmp_packet` | Builds the SNMP message for UDP port 161 |
| `parse_range` | Reads a port or range, such as `80` or `90-10000` |
| `parse_targets` | Turns the target into a list of IP addresses |
| `scan_port` | Checks one port and returns its service name and banner |
| `ping_os` | Guesses the operating system from a ping reply |
| `print_report` | Prints the report for one address |
| `main` | Asks the questions, runs the scan and prints the results |

### The top of the file

The program uses only modules that come with Python:

| Module | Used for |
|---|---|
| `ipaddress` | Checking addresses and listing the addresses in a network |
| `os` | Checking if the computer runs Windows |
| `socket` | Connecting to ports |
| `subprocess` | Running the `ping` command |
| `time` | Measuring the total time |
| `ThreadPoolExecutor` | Checking many ports at the same time |
| `random` | Choosing the ID of each DNS message |
| `struct` | Turning numbers into bytes for the UDP messages |

After the imports are the values that do not change while the program runs:

| Name | What it holds |
|---|---|
| `TOP_PORTS` | The 1000 default TCP ports |
| `UDP_PORTS` | The default UDP ports |
| `TIMEOUT` and `TRIES` | How long to wait and how many times to try. See [Settings](#settings). |
| `HTTP_PORTS` | Ports that usually belong to web servers |
| `SYS_DESCR` | The SNMP number of the system description, used for UDP port 161 |
| `OS_MARKERS` | Words to look for in a banner, and the operating system that each one means |

### `parse_range`

This function reads both a single number and a range. A single number is treated as a range that starts and ends at the same number:

```python
if "-" in text:
    first, last = text.split("-", 1)
else:
    first = text
    last = text
```

It then checks that the numbers are allowed and in the right order. If they are not, it raises a `ValueError`, which `main` shows as `Invalid input`.

| Input | Result |
|---|---|
| `80` | 1 port |
| `90-10000` | 9911 ports |
| `100-90` | Error, because the range goes down |
| `70000` | Error, because the highest port is 65535 |

The last line is `return range(first, last + 1)`. The `+ 1` is needed because a Python range stops just before its last number.

### `parse_targets`

This function checks three things, in this order:

| Check | Meaning | Example | Addresses |
|---|---|---|---|
| Is there a `/`? | Network | `202.92.128.0/24` | 254 |
| Does the part after the last dot start with a digit? | Address or range | `202.92.128.181` | 1 |
| | | `202.92.128.1-254` | 254 |
| None of these | Hostname | `pleni.upd.edu.ph` | 1 |

- For a network, `hosts()` lists the usable addresses. A `/24` has 256 addresses, but the first and last are reserved.
- For an address or range, only the last part can be a range. It is read by `parse_range`, so one address is simply a range of one.
- For a hostname, `socket.gethostbyname` asks DNS for the address.

### `scan_port`

This function checks one port of one address. It follows four steps.

**Step 1: choose the message to send.** TCP uses a `SOCK_STREAM` socket and UDP uses a `SOCK_DGRAM` socket. The message depends on the port:

| Port | Message | Banner |
|---|---|---|
| TCP web ports, such as 80 and 8080 | HTTP `HEAD` request | The reply of the web server |
| Other TCP ports | None | Whatever the service sends first |
| UDP 53 | DNS query | The size of the DNS reply |
| UDP 161 | SNMP request | The system description of the device |
| Other UDP ports | Empty message | Whatever the service sends back |

**Step 2: contact the port and collect its reply.** This is the most important part of the program:

```python
reply = None
for attempt in range(TRIES):
    try:
        with socket.socket(socket.AF_INET, socket_type) as sock:
            sock.settimeout(TIMEOUT)
            sock.connect((ip, port))
            if protocol == "TCP":
                reply = b""  # connecting already proves that a TCP port is open
            sock.send(request)
            reply = sock.recv(1024)
    except TimeoutError:
        pass  # no answer, so try again with a new connection
    except OSError:
        break  # refused or unreachable, so trying again will not help

    if reply is not None:
        break  # the port is open, so stop trying
```

The value of `reply` shows what is known about the port:

| `reply` | Meaning |
|---|---|
| `None` | Nothing has proven that the port is open |
| `b""` | The port is open, but it sent no banner |
| Anything else | The port is open, and this is its reply |

TCP and UDP differ in how a port is proven open. For TCP, a successful connection is enough. UDP has no connection, and `connect` only remembers the address, so the port must send a reply.

**Step 3: turn the reply into a readable banner.** The bytes become text, and only the first 200 characters are kept. For SNMP, the description comes after `SYS_DESCR` and two more bytes, so those are skipped.

**Step 4: look up the service name.** `socket.getservbyport` returns the usual service for a port number, such as `http` for 80. If there is none, the name is `Unknown Service`.

The function returns the service name and the banner. If the port is not open, it returns `None`.

### `build_packet`: the DNS message

For UDP port 53, `build_packet` builds a DNS message that asks for the IPv4 address of `www.google.com`. The message has a header of 12 bytes and a question of 20 bytes.

`struct.pack` turns each number into bytes. Its first input says how:

| Code | Meaning | Example | Result |
|---|---|---|---|
| `">H"` | A number in 2 bytes, with the larger part first | `struct.pack(">H", 1)` | `00 01` |
| `"B"` | A number in 1 byte | `struct.pack("B", 3)` | `03` |
| `"c"` | One character | `struct.pack("c", b"w")` | `77` |

The header is six numbers of 2 bytes each, so each line of the code adds one field. The ID is random, so every message is different.

#### Reading the header

This is a message, followed by the start of a reply captured during testing:

```
          ID     Flags  Questions  Answers  Other records
Message:  4f 0a  01 00  00 01      00 00    00 00 00 00
Reply:    4f 0a  81 80  00 01      00 08    00 00 00 00
```

In plain words, the message says: "This is message 4f0a. I have one question. Please look up the answer for me." The reply says: "This is the reply to message 4f0a. There was no error, and I have 8 answers."

To understand the flags, look at the bits. Each hex digit is 4 bits:

| Flags | Hex digit | Bits | Meaning |
|---|---|---|---|
| Message | `0` | `0000` | The first bit is 0, so this is a question |
| | `1` | `0001` | The last bit is 1, which asks the server to look up the answer |
| | `0` | `0000` | Nothing special |
| | `0` | `0000` | Not used in a question |
| Reply | `8` | `1000` | The first bit is 1, so this is a reply |
| | `1` | `0001` | Copied from the message |
| | `8` | `1000` | The first bit is 1, so this server can look up answers for others |
| | `0` | `0000` | The status, which is 0 (no error) |

Common status values are 0 (no error), 2 (server problem), 3 (name does not exist) and 5 (refused).

#### Reading the question

DNS does not send the dots in a name. Each part starts with its length, and `00` marks the end. This loop in `build_packet` does that work:

```python
for part in split_url:
    packet += struct.pack("B", len(part))
    for s in part:
        packet += struct.pack('c',s.encode())
packet += struct.pack("B", 0)  # End of String
```

After the name are the type and the class. The full question looks like this:

```
03 77 77 77   06 67 6f 6f 67 6c 65   03 63 6f 6d   00    00 01   00 01
3  w  w  w    6  g  o  o  g  l  e    3  c  o  m    end   type    class
```

Type 1 (A) means an IPv4 address, and class 1 (IN) means the internet. The reply repeats this question before its answers.

#### Reading the answers

Every answer in this reply is 16 bytes. This is the first one:

```
c0 0c   00 01   00 01   00 00 00 c6   00 04    8e fb 9d 77
name    type    class   198 seconds   length   142.251.157.119
```

- `c0 0c` means "the same name as in the question", so the name is not repeated.
- The seconds tell a computer how long it may remember the answer.
- The length is 4, because an IPv4 address has 4 bytes.

The size of the reply is 12 (header) + 20 (question) + 8 x 16 (answers) = 160 bytes.

#### What `mp2.py` does with the reply

`mp2.py` counts any reply as an open port. It shows only the size, such as `DNS server replied with 160 bytes`, and does not check the status. Even a reply that says "refused" shows that something answered.

### `build_snmp_packet`: the SNMP message

SNMP lets you ask a device, such as a router or printer, for facts about itself. For UDP port 161, `build_snmp_packet` builds a message that asks for `sysDescr`, which is short for system description. It is a line of text that often includes the model and operating system, so it is useful for both the banner and the OS hint.

The message is 40 bytes. It is made of boxes inside boxes:

```
30 26                                       message, 38 bytes inside
   02 01 01                                 version = 1, which means SNMPv2c
   04 06 70 75 62 6c 69 63                  community = "public"
   a0 19                                    get request, 25 bytes inside
      02 01 01                              request ID = 1
      02 01 00                              error status = 0
      02 01 00                              error index = 0
      30 0e                                 list of questions, 14 bytes inside
         30 0c                              question, 12 bytes inside
            06 08 2b 06 01 02 01 01 01 00   sysDescr
            05 00                           empty, for the device to fill in
```

In plain words, the message says: "My password is `public`. Please send me your system description."

#### Reading type, length and value

Every item starts with its type and its length, followed by its value. For example, `04 06 70 75 62 6c 69 63` is text (`04`), 6 bytes long (`06`), with the value `public`.

| Type | Meaning |
|---|---|
| `02` | Number |
| `04` | Text |
| `05` | Empty |
| `06` | The number of a fact, called an OID |
| `30` | A box that holds other items |
| `a0` | A get request |
| `a2` | A response |

#### Reading `sysDescr`

Every fact in SNMP has a number called an OID. For `sysDescr` it is `1.3.6.1.2.1.1.1.0`. In hex, the first two numbers share one byte (1 x 40 + 3 = 43, which is `2b`), and every other number has its own byte:

```
1.3  6   1   2   1   1   1   0
2b   06  01  02  01  01  01  00
```

This is the value of `SYS_DESCR` in the code.

#### How the code builds it

The length of a box is written before its contents, so `build_snmp_packet` builds the message from the inside out: first the question, then the get request, then the whole message. This is the middle part:

```python
request = struct.pack("BBB", 0x02, 1, 1)  # Request ID
request += struct.pack("BBB", 0x02, 1, 0)  # Error status
request += struct.pack("BBB", 0x02, 1, 0)  # Error index
request += question
request = struct.pack("BB", 0xA0, len(request)) + request  # Get request box
```

`"BBB"` packs three numbers into 1 byte each: the type, the length and the value. The lines with `+=` add to the end. The last line is different, because it adds the type and the length to the front.

#### Reading the SNMP reply

This reply is only an example, because no device replied to this message during testing. It has the same layout as the message, with three changes:

| Part | Message | Reply |
|---|---|---|
| Main box | `a0`, a get request | `a2`, a response |
| Value after `sysDescr` | `05 00`, empty | `04 10 4c 69 6e 75 78 20 72 6f 75 74 65 72 20 35 2e 34`, the text `Linux router 5.4` |
| Lengths of the four boxes | `26`, `19`, `0e`, `0c` | `36`, `29`, `1e`, `1c`, because the value is 16 bytes longer |

#### What `mp2.py` does with the SNMP reply

```python
before, identifier, description = reply.partition(SYS_DESCR)
banner = description[2:].decode("ascii", errors="ignore")
```

The first line finds `sysDescr` in the reply and takes everything after it. The second line skips two bytes, the type and the length, and turns the rest into text. For the example above, the banner is `Linux router 5.4` and the OS hint is `Linux (linux on port 161)`.

If there is no reply, the port is shown as `[NO REPLY]`. SNMP may be turned off, the port may be blocked, or the community may not be `public`. SNMP devices ignore a wrong community without sending an error. Some devices also accept only SNMP version 3, so they ignore this version 2c message.

To build both UDP messages yourself, one step at a time, follow [udp_guide.md](../udp_guide.md).

### `ping_os`: how the OS is guessed

The banners are checked first, because a word such as `ubuntu` names the operating system directly. If no banner helps, the ping reply is used.

Every ping reply contains a number called the TTL. It starts at a value that depends on the operating system, and every router on the way lowers it by 1:

| TTL in the reply | Usual starting value | Guess |
|---|---|---|
| 1 to 64 | 64 | Linux/macOS |
| 65 to 128 | 128 | Windows |
| 129 to 255 | 255 | Network device |

For example, a TTL of 52 most likely started at 64, so the guess is `Linux/macOS (ping TTL 52)`. This can be wrong, because some firewalls and routers also start at 64.

`ping_os` does this work. It runs the `ping` command, waits up to 2 seconds and reads the number after `TTL=`. If there is no reply, it returns `Unknown`.

### `print_report`

This function prints the report for one address. It looks for every word of `OS_MARKERS` in every banner:

```python
for port, service, banner in open_ports:
    for marker in OS_MARKERS:
        if marker in banner.lower():
            os_name = OS_MARKERS[marker]
            os_hints.append(f"{os_name} ({marker} on port {port})")
```

The banner is changed to lowercase first, so `Ubuntu` and `ubuntu` both match. If no word is found, the ping guess is used instead.

The table shows only the first line of each banner, or `-` if there is none. In `{port:<8}`, the `<8` makes the text at least 8 characters wide, which keeps the columns straight.

### `main`

**Step 1: ask what to scan.** Each question has a default for an empty answer. If an answer is not valid, the program prints a message and stops.

**Step 2: decide how many addresses to scan together.**

```python
batch_size = threads // len(ports)
if batch_size < 1:
    batch_size = 1
```

The goal is to keep every thread busy. With 500 threads:

| Ports | Addresses scanned together |
|---|---|
| 1 | 500 |
| 2 | 250 |
| 1000 | 1 |

**Step 3: scan one batch at a time.** The thread pool runs many checks at the same time:

- `pool.submit(scan_port, ip, port, protocol)` starts a check and continues without waiting for it.
- `job.result()` waits for that check to finish and gets what it returned.

All checks in a batch are started first, and the results are collected after. The checks can finish in any order, but the results are always printed in order.

```python
pool.shutdown(cancel_futures=True)  # lets Ctrl+C skip the waiting ports
```

This line is inside `finally`, so it runs even if the scan is stopped. It cancels the checks that have not started yet.

The last lines of the file are:

```python
if __name__ == "__main__":
    main()
```

They run `main` only when the file is started directly. Another program can import `mp2.py` without starting a scan.

## Settings

These are near the top of the file, after the port list:

| Setting | Value | Meaning |
|---|---|---|
| `UDP_PORTS` | `(53, 161)` | UDP ports to scan by default |
| `TIMEOUT` | `1.5` | Seconds to wait for a connection or a reply |
| `TRIES` | `2` | How many times to contact a port that does not answer |

Most of the scan time is spent waiting for ports that do not answer. As a rough guide:

```
seconds = addresses x ports / threads x TIMEOUT x TRIES
```

A port that does not answer always takes at least 3 seconds (1.5 seconds x 2 tries), even in a small scan. More tries can find more servers on an unreliable network, but the scan takes longer.

Keep `TIMEOUT` above 1 on Windows, which takes about 1 second to report a refused connection. With a shorter `TIMEOUT`, a closed port looks like one that does not answer, so it is tried again for no reason.

## Limitations

- IPv4 only.
- Results can change between scans. Some servers or firewalls do not answer every connection.
- An open port may show no banner when the server takes longer than `TIMEOUT` to reply. A higher `TIMEOUT`, such as `2`, can help.
- Port 53 can be falsely reported as open. Some routers and internet providers answer DNS messages meant for other addresses. To check, scan port 53 of `192.0.2.1`, a reserved address where nothing exists. If it shows `[OPEN]`, the port 53 results on that network are not reliable.
- OS detection is only a guess. It shows `Unknown` when no banner names an operating system and the address does not answer a ping.
- Ports that use encryption, such as 443, are reported as open but usually have no banner.
- SNMP uses version 2c and the community name `public`. Devices with a different name, or that accept only version 3, are shown as `[NO REPLY]` even if port 161 is open.
- Most UDP services ignore an empty message, so UDP ports other than 53 and 161 may be open but show `[NO REPLY]`.

## Notes

- The TCP port list comes from the `nmap-services` file of [Nmap](https://nmap.org).
- Please scan only the systems that you own or have permission to test.
