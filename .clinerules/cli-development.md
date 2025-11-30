# Cline CLI Development Guide

## Build Process

```bash
# Build
npm run compile-cli

# Output
cli/bin/ ├── cline        # Main executable
         ├── cline-host   # Host server
         └── (others)
```

## CLI Usage

```bash
# Start task
./cli/bin/cline "Task description"

# Interactive mode
./cli/bin/cline

# Commands
auth   config  task  version
```

**Flags:**
```
-m, --mode (plan/act)   - default: plan
-v, --verbose           - debug mode
-h, --help              - show help
```

## Troubleshooting

| Issue | Fix |
|-------|-----|
| `vscode module not found` | `npm run build-cli-standalone` |
| Binaries not working | `chmod +x cli/bin/cline` |
| Connection errors | Start `cline-host` |

## Best Practices

- Use `npm run compile-cli` for builds
- Keep `cli/bin/` in PATH
- Test with `./cli/bin/cline --help`
- Use `--verbose` for debugging