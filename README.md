# Alder Direct for LG webOS (Archived — Consolidated into `Alder-webOS`)

> **This repository has been consolidated into [mountaincastle47/Alder-webOS](https://github.com/mountaincastle47/Alder-webOS) as a `--no-p2p` build flavor.**
>
> - **Download latest `.ipk`:** Go to [Alder-webOS Releases](https://github.com/mountaincastle47/Alder-webOS/releases/latest) and download **`com.mountaincastle47.alderdirect_<version>_all.ipk`**.
> - **Build from source:** In `Alder-webOS`, run `npm run package:ipk:nop2p` (or `npm run package:ipk:all` for both editions).
> - **Same App ID & Service ID:** `com.mountaincastle47.alderdirect` / `com.mountaincastle47.alderdirect.service` (upgrades cleanly in place and can coexist side-by-side with Standard Alder).

---

A **direct HTTP/HTTPS-only** edition of [Alder-webOS](https://github.com/mountaincastle47/Alder-webOS) built for households and Debrid/HTTP-addon setups that want **zero BitTorrent / P2P streaming code** shipped in the app.

- **App ID:** `com.mountaincastle47.alderdirect`
- **Service ID:** `com.mountaincastle47.alderdirect.service` (CORS-free bundled Luna Node.js proxy)
- **Target Hardware:** LG CineBeam Q (`HU710PB-GL`, software `03.00.30` / webOS 6.0 / Chromium 79) and compatible LG webOS TVs/projectors.

## Why Zero-P2P?
- Unconditionally rejects `infoHash`, `magnet:`, `udp://`, `bittorrent://`, and any non-`http://` / non-`https://` stream URL at the resolver level.
- No P2P toggle, no external streaming server setting, no torrent code anywhere in the built bundle (verified by automated unit tests and binary audit).
- Ideal for HTTPS Debrid caches and direct-stream Stremio addons.

## Highlights
- **Alder TV "House Lights" UI/UX:** Warm obsidian (`#0E0C0A`) + tungsten (`#F3D9B1`) palette, horizontal Top Bar (`Home`, `Movies`, `Shows`, `My Alder`, `Discover`, `Anime Schedule`, Search, Addons, Settings, Profile, Live Clock), focus-driven full-bleed hero backdrop, wide 16:9 Continue Watching cards, and dimmed unfocused cards.
- **Full Korean (`한국어`) & English (`English`) UI:** Instant language switching with natural Korean translations across all screens and 63 world language names.
- **CineBeam Q Codec-Safe Stream Ranking:** Prioritizes H.264/HEVC · AAC/AC-3/E-AC-3 · HDR10 and flags DTS/TrueHD/Dolby Vision-only releases.
- **Smart Subtitles & Auto-Sync:** OpenSubtitles v3 supplement, `.srt`/`.vtt`/`.smi` (UTF-8 & EUC-KR), pure-JS Auto-Sync with 0ms cache, priority language selector, and customizable position/size/color/delay.
- **TV Remote D-Pad Engine:** O(1) fast paths, LG IR Back/D-pad/Enter key codes, and classic `file://`-safe Chromium 79 IIFE bundle.

## Install
Download the latest `.ipk` from [Releases](https://github.com/mountaincastle47/Alder-webOS-NoP2P/releases) and install via **webOS Dev Manager** or:
```powershell
ares-install -d <device> com.mountaincastle47.alderdirect_<version>_all.ipk
```

## Build & Verify
```powershell
npm install
npm test
npm run package:ipk
node scripts/run-ipk-virtual.mjs --check-only
```

## Credits
Built on top of and inspired by:
- [aradhyas8/Alder](https://github.com/aradhyas8/Alder)
- [Zaarrg/stremio-community-v5](https://github.com/Zaarrg/stremio-community-v5)
- [allecsc/Stremio-Kai](https://github.com/allecsc/Stremio-Kai)
- [mountaincastle47/Stremio-Kai-RTX-VSR](https://github.com/mountaincastle47/Stremio-Kai-RTX-VSR)

## Support
If this project is useful to you: [Buy Me a Coffee](https://buymeacoffee.com/fdjs3tizpw)
