# dsh-wsl-power

> **DSH 0.4.1-alpha.1:** verified against DeepSeek Harness `0.4.1-alpha.1` (`engines.dsh: ^0.4.1-alpha.1`).

DeepSeek Harness plugin: Windows power state from WSL: active power plan, battery status and sleep settings.

Part of **[dsh-wsl-kit](https://github.com/173787247/dsh-wsl-kit)**.

[中文说明 → README.zh.md](./README.zh.md)

## Install

```sh
dsh plugin --profile web add github:173787247/dsh-wsl-power
```

## Usage

```
win_power             # active plan, battery, sleep setting
```

## Notes

Reads the active scheme with `powercfg`. `battery` is absent on desktops.
`sleepAcSeconds` is the AC standby timeout; `0` means never.

## Requirements

- Windows with WSL, and DeepSeek Harness running inside it.

## Tests

```sh
npm test
```

The unit tests run anywhere. The live tests are skipped outside WSL.

## Compatibility

| Field | Value |
|-------|-------|
| **Plugin** | `dsh-wsl-power` **0.1.0** |
| **Minimum dsh** | ≥ **0.4.1-alpha.1** (web UI one-shot `?token=` on Windows relay `:3081`) |
| **Latest verified** | See [dsh-wsl-kit Compatibility](https://github.com/173787247/dsh-wsl-kit#compatibility-2026-09) (currently **`0.4.1-alpha.1`**) — single source of truth for the suite |
| **Kit set** | `full` or install alone |

## License

MIT
