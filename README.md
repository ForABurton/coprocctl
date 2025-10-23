# coprocctl — manage and inspect Bash coprocs

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
![Built with: Bash](https://img.shields.io/badge/built%20with-Bash-1f425f.svg)
![Status: Personal Project](https://img.shields.io/badge/status-personal-lightgrey.svg)
![Stage: Experimental](https://img.shields.io/badge/stage-experimental-orange.svg)

`coprocctl` is a small and currently extremely experimental Bash utility that helps you **launch, inspect, manage, and generate code** for Bash co-processes (`coproc`).  
It provides a unified command for monitoring, debugging, and cleaning up coprocs in an interactive or scripted way, as opposed to declaring about them and just forgetting about them and littering up your session as you can see with declare.

---

## Features

- Launch and track named coprocs
- Inspect PID, file descriptors, CPU, memory, and elapsed time
- Clean up and close file descriptors safely
- Trace coproc process details and open FDs
- Interactive “top”-style monitor
- Generate code templates for interacting with a coproc
- Optional JSON output for scripting

---

## Usage

```
source coproctool.sh
coprocctl [action] [target] [options]
```

### Actions

| Action | Description |
|--------|--------------|
| `launch <name> <command>` | Start a new named coproc |
| `status [name]` | Show all or one coproc |
| `kill [name]` | Send a signal to a coproc (default: SIGTERM) |
| `cleanup [name]` | Close FDs and unset variables |
| `trace [name]` | Show process info and open FDs |
| `top` | Interactive live monitor |
| `codegen <name> [variant]` | Generate Bash code to interact with a coproc |
| `help` | Show usage and examples |

---

### Options

| Option | Description |
|---------|-------------|
| `--signal, -s <SIG>` | Signal for kill mode (default: TERM) |
| `--json` / `--text` | Output format |
| `--interval, -i N` | Refresh interval for `top` mode (default: 2s) |
| `--embed` | Compact one-liner output for codegen |
| `--close` | Auto-close FDs in generated code |

---

## Code Generation

`coprocctl codegen` can emit small Bash snippets for different I/O patterns.

| Variant | Description |
|----------|--------------|
| `basic` | Simple send/receive example |
| `loop` | Continuous read/write loop |
| `nonblock` | Non-blocking read example |
| `jsonstream` | JSON line-stream handler (uses `jq`) |
| `binary` | Binary data example using `dd` and `hexdump` |

Example:

```
coprocctl codegen myjob loop --close
```

Output:

```
# Continuous read loop for coproc 'myjob'
exec {fdin}>&5
exec {fdout}<&6
while read -r line <&$fdout; do
  echo "[myjob] -> $line"
done &
while true; do
  read -p "> " cmd || break
  echo "$cmd" >&$fdin
done

# Cleanup
exec {fdin}>&-
exec {fdout}>&-
```

---

## Interactive Monitor (`top`)

```
coprocctl top
```

Controls:

- ↑ / ↓ — change sort (CPU / memory)
- `k` — kill a coproc
- `c` — cleanup
- `q` — quit

---

## Examples

```
coprocctl launch myjob sleep 30
coprocctl status myjob
coprocctl top
coprocctl kill myjob
coprocctl cleanup myjob
```

Code generation:

```
coprocctl codegen myjob basic
coprocctl codegen myjob jsonstream --embed
```

---

## Output Examples

**Text:**
```
NAME            PID      STATE   CPU%  MEM%  RSS  ELAPSE  FDs
myjob           8421     alive   0.0   0.1   1M   00:00   [0]=5 [1]=6
```

**JSON:**
```
[
  { "name": "myjob", "pid": 8421, "fd_in": 5, "fd_out": 6, "variant": "basic" }
]
```

---

## Installation

Clone and source it:

```
git clone https://github.com/yourname/coproctool.git
source coproctool/coproctool.sh
```

Or add to your `.bashrc`:

```
source /path/to/coproctool.sh
```

---

## Requirements

- Bash ≥ 4.0  
- Linux (uses `/proc`)  
- `jq` for JSON pretty-printing

---