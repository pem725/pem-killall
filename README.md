# pem-killall

Interactive process killer with preview, selection, and zombie detection.

## Installation

```bash
# Option 1: Add to ~/.local/bin (typically already in PATH)
cp pem-killall ~/.local/bin/
chmod +x ~/.local/bin/pem-killall

# Option 2: Add this repo's scripts directory to PATH
# In your ~/.zshrc:
export PATH="$PATH:/path/to/this/repo/scripts"
```

## Usage

```bash
pem-killall <pattern> [OPTIONS]
```

### Options

| Flag | Description |
|------|-------------|
| `-f, --force` | Skip preview, kill ALL matching processes immediately |
| `-h, --help` | Show help message |

### Interactive Selection

After preview, you can select processes to kill:

| Input | Description |
|-------|-------------|
| `3` | Kill process #3 |
| `1,3,5` | Kill processes #1, #3, #5 |
| `2-5` | Kill processes #2 through #5 |
| `1,3-5,8` | Combined selection |
| `a` or `all` | Kill all matched processes |
| `q` or `quit` | Abort without killing |

## Examples

```bash
# Preview & interactively select processes matching 'claude'
pem-killall claude

# Match anything with 'node' and 'server' in command
pem-killall "node.*server"

# Force kill all matches (skip preview)
pem-killall claude -f
```

## Features

- **Partial matching**: Matches pattern anywhere in process name or command line
- **Child process detection**: Shows descendant processes indented under parents
- **Zombie detection**: Reports zombies (can't be killed) with their parent PID
- **Color-coded states**: R=running (green), S=sleeping (cyan), Z=zombie (red), D=uninterruptible (yellow)
- **Safe defaults**: Preview mode by default, requires confirmation before killing

## Process States

| State | Color | Meaning |
|-------|-------|---------|
| R | Green | Running |
| S | Cyan | Sleeping (interruptible) |
| I | Cyan | Idle |
| D | Yellow | Uninterruptible sleep (usually I/O) |
| Z | Red | Zombie (defunct, cannot be killed) |

## Notes

- Uses `SIGKILL (-9)` for immediate termination
- Zombies cannot be killed; they're waiting for their parent to call `wait()`. Kill or fix the parent process to clear them.
- Script excludes itself and grep processes from results

## License

MIT
