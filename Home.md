![TeleStreamBot Wiki](https://raw.githubusercontent.com/ShinraBanshouNoRyuushin/TeleStreamBot/Master/docs/assets/hero-banner.webp)

# TeleStreamBot Wiki

Technical documentation for **TeleStreamBot** (`v4.47.0`) — high-throughput Telegram desktop media streamer & 8-way parallel uploader powered by patched TDLib `v1.8.71` (`32 MiB` Fair-Share scheduler).

## Key Highlights

- **Patched TDLib `v1.8.71`:** Raises `MAX_UPLOAD_RESOURCE_LIMIT` to `32 MiB` with `Mode::FairShare` across 8 simultaneous upload lanes.
- **Zero-Port IPC & Split SOCKS5:** Clean local IPC with isolated proxy routing for Telegram DCs.
- **Permanent TDLib Cache:** Hash-keyed `tdlib-cache` pre-release eliminates multi-hour rebuilds in CI.

## Navigation

- [[Architecture and Quickstart|Architecture-and-Quickstart]]
- [Repository Home](https://github.com/ShinraBanshouNoRyuushin/TeleStreamBot)
- [Discussions Hub](https://github.com/ShinraBanshouNoRyuushin/TeleStreamBot/discussions)
- [Issues Tracker](https://github.com/ShinraBanshouNoRyuushin/TeleStreamBot/issues)
- [Master Engineering Board](https://github.com/users/ShinraBanshouNoRyuushin/projects/1)
