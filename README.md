# Scoop Bucket for Hannes Software

Official [Scoop](https://scoop.sh/) bucket for **Hannes Software** — local-first, offline-capable desktop music production tools, protocol diagnostic analyzers, and clinic workbenches for Windows (all Community Editions are free).

- **Website**: [hannes-software.com](https://hannes-software.com/)
- **Music Tools Hub**: [hannes-software.com/music-tools/](https://hannes-software.com/music-tools/)
- **Audio Demos & Walkthroughs**: [YouTube (@HannesSoftware)](https://www.youtube.com/@HannesSoftware)

## Quick Start

```powershell
scoop bucket add hannes-software https://github.com/hannes-wan/scoop-hannes-software
```

Install any app cleanly without admin privileges:

```powershell
scoop install hannes-software/thump-forge
scoop install hannes-software/tone-forge
scoop install hannes-software/jamloom
scoop install hannes-software/score-craft
```

## Available Manifests (15 Apps)

| Manifest | Application | Version | Links |
| --- | --- | --- | --- |
| `thump-forge` | **Thump Forge** | `0.1.1` | [Product](https://hannes-software.com/thump-forge/) · [Releases](https://github.com/hannes-wan/thump-forge-official) |
| `tone-forge` | **Tone Forge** | `0.1.2` | [Product](https://hannes-software.com/tone-forge/) · [Releases](https://github.com/hannes-wan/tone-forge-official) |
| `jamloom` | **JamLoom** | `0.1.2` | [Product](https://hannes-software.com/jamloom/) · [Releases](https://github.com/hannes-wan/jamloom-official) |
| `score-craft` | **Score Craft** | `0.1.1` | [Product](https://hannes-software.com/score-craft/) · [Releases](https://github.com/hannes-wan/score-craft-official) |
| `melody-craft` | **Melody Craft** | `0.1.1` | [Product](https://hannes-software.com/melody-craft/) · [Releases](https://github.com/hannes-wan/melody-craft-official) |
| `fretboard-lab` | **Fretboard Lab** | `0.2.0` | [Product](https://hannes-software.com/fretboard-lab/) · [Releases](https://github.com/hannes-wan/fretboard-lab-official) |
| `type-piano` | **Type Piano** | `0.1.6` | [Product](https://hannes-software.com/type-piano/) · [Releases](https://github.com/hannes-wan/type-piano-official) |
| `backbeat-forge` | **Backbeat Forge** | `0.1.9` | [Product](https://hannes-software.com/backbeat-forge/) · [Releases](https://github.com/hannes-wan/backbeat-forge-official) |
| `lowend-forge` | **LowEnd Forge** | `0.1.11` | [Product](https://hannes-software.com/lowend-forge/) · [Releases](https://github.com/hannes-wan/lowend-forge-official) |
| `practice-rack` | **Practice Rack** | `0.1.10` | [Product](https://hannes-software.com/practice-rack/) · [Releases](https://github.com/hannes-wan/practice-rack-official) |
| `session-craft` | **Session Craft** | `0.1.10` | [Product](https://hannes-software.com/session-craft/) · [Releases](https://github.com/hannes-wan/session-craft-official) |
| `rtsp-inspector` | **RTSP Inspector** | `1.0.5` | [Product](https://hannes-software.com/rtsp-inspector/) · [Releases](https://github.com/hannes-wan/rtsp-inspector-official) |
| `bus-scope` | **Bus Scope** | `0.1.10` | [Product](https://hannes-software.com/bus-scope/) · [Releases](https://github.com/hannes-wan/bus-scope-official) |
| `pcap-surgery` | **PCAP Surgery** | `0.1.10` | [Product](https://hannes-software.com/pcap-surgery/) · [Releases](https://github.com/hannes-wan/pcap-surgery-official) |
| `dental-ark` | **Dental Ark** | `0.1.6` | [Product](https://hannes-software.com/dental-ark/) · [Releases](https://github.com/hannes-wan/dental-ark-official) |

## Notes

- All manifests point directly to official GitHub Release installers and are verified with SHA-256 checksums (`SHA256SUMS`).
- For Windows VST3 plugin installation (such as **Thump Forge**), you can also run the standard NSIS setup installer directly from each product's GitHub Releases page or [hannes-software.com](https://hannes-software.com/).
- Linux builds (`.AppImage`, `.deb`, `.rpm`) are published on the corresponding `*-official` GitHub Releases pages.
