# Advanced TCP Port Scanner

A multi-threaded Python TCP port scanner with CLI and interactive modes, service banner grabbing, and structured report logging for authorized network auditing and SOC practice.

## Features

- Multi-threaded TCP port scanning using Python `socket` and `threading`
- CLI mode (`argparse`) and interactive prompt mode
- Basic TCP banner grabbing to identify exposed services
- Configurable per-port timeout and error handling
- Color-coded terminal output (`colorama`) and report export to `scan_results.txt`

## Installation

```bash
git clone https://github.com/toobaliscious/Syntcexhub_Port_scanner.git
cd Syntcexhub_Port_scanner
pip install -r requirements.txt
```

## Usage

### CLI Mode

```bash
python port_scanner.py <target_ip> <start_port> <end_port> [--timeout SECONDS]
```

Example (loopback test):

```bash
python port_scanner.py 127.0.0.1 20 100 --timeout 1
```

### Interactive Mode

```bash
python port_scanner.py
```

Enter the target IP, start port, and end port when prompted. Scan output is saved to `scan_results.txt` in the current working directory.

## Sample Output

```text
[OPEN] Port 22 | SSH-2.0-OpenSSH
[CLOSED] Port 80
[OPEN] Port 443 | No banner
```

## Ethical Use Disclaimer

This tool is strictly intended for educational use and authorized security testing. Never scan hosts or networks without explicit permission.
