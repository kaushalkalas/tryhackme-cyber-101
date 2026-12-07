# Nmap

- Scans ports instead of using telnet
<img width="1295" height="581" alt="image" src="https://github.com/user-attachments/assets/7f444abf-a009-4446-8100-55926ebc6e75" />
<img width="1297" height="487" alt="image" src="https://github.com/user-attachments/assets/104325c5-a484-433f-936d-ff6e976917b2" />
<img width="1188" height="573" alt="image" src="https://github.com/user-attachments/assets/e96316f2-7a7c-457b-a135-126464658ef7" />
<img width="1721" height="561" alt="image" src="https://github.com/user-attachments/assets/cd4a8d64-476a-4821-81a0-52535b54674f" />


| **Option** | **Explanation** |
| :--- | :--- |
| `-sL` | List scan – list targets without scanning |

### Host Discovery

| **Option** | **Explanation** |
| :--- | :--- |
| `-sn` | Ping scan – host discovery only |

### Port Scanning

| **Option** | **Explanation** |
| :--- | :--- |
| `-sT` | TCP connect scan – complete three-way handshake |
| `-sS` | TCP SYN scan – only first step of the three-way handshake |
| `-sU` | UDP scan |
| `-F` | Fast mode – scans the 100 most common ports |
| `-p[range]` | Specifies a range of port numbers – `-p-` scans all ports |
| `-Pn` | Treat all hosts as online – scan hosts that appear to be down |

### Service Detection

| **Option** | **Explanation** |
| :--- | :--- |
| `-O` | OS detection |
| `-sV` | Service version detection |
| `-A` | OS detection, version detection, and other additions |

### Timing

| **Option** | **Explanation** |
| :--- | :--- |
| `-T<0-5>` | Timing template – paranoid (0), sneaky (1), polite (2), normal (3), aggressive (4), and insane (5) |
| `--min-parallelism <numprobes>` and `--max-parallelism <numprobes>` | Minimum and maximum number of parallel probes |
| `--min-rate <number>` and `--max-rate <number>` | Minimum and maximum rate (packets/second) |
| `--host-timeout <time>` | Maximum amount of time to wait for a target host |

### Real-time Output

| **Option** | **Explanation** |
| :--- | :--- |
| `-v` | Verbosity level – for example, `-vv` and `-v4` |
| `-d` | Debugging level – for example, `-d` and `-d9` |

### Report

| **Option** | **Explanation** |
| :--- | :--- |
| `-oN <filename>` | Normal output |
| `-oX <filename>` | XML output |
| `-oG <filename>` | Grep-able output |
| `-oA <basename>` | Output in all major formats |

