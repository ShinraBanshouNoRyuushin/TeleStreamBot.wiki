# TeleStreamBot Wiki — Architecture & Quickstart

## 8-Lane Fair-Share Architecture

- Stock TDLib caps upload resources at `4 MiB` with greedy allocation, starving concurrent uploads.
- TeleStreamBot patches `FileUploadManager.cpp` (`32 MiB` budget) and `ResourceManager.cpp` (`Mode::FairShare`) so all 8 lanes in a batch upload simultaneously at balanced speed with native album grouping.
- **Download:** [Latest Permanent Release](https://github.com/ShinraBanshouNoRyuushin/TeleStreamBot/releases/latest).

