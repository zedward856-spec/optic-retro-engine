# optic-retro-engine

The download source of **Optic Retro**, the retro-console app for the M5Stack CardputerZero
(Raspberry Pi CM0, Debian trixie arm64). The app itself is small; on first use of a console it
downloads that console's emulator from this repo's latest release, checks it against the
sha256 in `engine.json`, and unpacks it into `~/.local/share/optic-retro/`.

Nothing here is a game. No ROMs, no BIOS files.

## What's in a release

| File | What |
|---|---|
| `engine.json` | Every file below with its size and sha256. The app refuses any file that doesn't match. |
| `retroarch-<version>.gz` | A minimal RetroArch build for the CardputerZero (see below). |
| `<core>_libretro.so.gz` | One emulator ("libretro core") each, aarch64, gzip'd. |
| `games.json` | The app's **Get games** list: free, legally downloadable homebrew only (Homebrew Hub and similar). |

## RetroArch (GPL-3.0)

- Source: RetroArch **v1.22.2** (git `69a4f0e`), https://github.com/libretro/RetroArch/tree/v1.22.2, **unmodified**.
- Configured as in [`retroarch/config.mk`](retroarch/config.mk): the file RetroArch's `./configure` wrote (local paths shortened). Wayland/EGL with GLES2, ALSA, udev input, RGUI menu only. No X11, Qt, ffmpeg, networking or KMS.
- Compiled with Zig 0.13 (`zig cc -target aarch64-linux-gnu.2.38 -mcpu=cortex_a53`) against Debian trixie arm64 headers and libraries, then stripped.
- Licence: GPL-3.0, [`retroarch/COPYING`](retroarch/COPYING). The corresponding source is the upstream tag above. If you need it from us instead, open an issue.

## Emulators

Each core is the **unmodified** aarch64 build from libretro's official buildbot
(https://buildbot.libretro.com/nightly/linux/aarch64/latest/), only re-compressed with gzip.
Licences are as the cores declare them in libretro's core info files; the source of each is
at the link given.

**Non-commercial licences:** some cores (marked *Non-commercial*, *MAME* or *Custom
Non-Commercial*) may be shared for free but not sold or used commercially. They're here, free,
on those terms. Don't sell them or bundle them with something you sell.

| Core file | Emulator | Licence | Source |
|---|---|---|---|
| `2048_libretro.so.gz` | 2048 | Public Domain | https://github.com/libretro/libretro-2048 |
| `81_libretro.so.gz` | Sinclair - ZX 81 (EightyOne) | GPLv3 | https://github.com/libretro/81-libretro |
| `a5200_libretro.so.gz` | Atari - 5200 (a5200) | GPL-2.0-or-later | https://github.com/libretro/a5200 |
| `arduous_libretro.so.gz` | Arduboy (Arduous) | GPLv3 | https://github.com/libretro/arduous |
| `atari800_libretro.so.gz` | Atari - 400/800/600XL/800XL/130XE/5200 (Atari800) | GPL-2.0-or-later | https://github.com/libretro/libretro-atari800 |
| `bk_libretro.so.gz` | Elektronika - BK-0010/BK-0011(M) | HPND | https://github.com/libretro/bk-emulator |
| `bluemsx_libretro.so.gz` | MSX/SVI/ColecoVision/SG-1000 (blueMSX) | GPLv2 | https://github.com/libretro/blueMSX-libretro |
| `cannonball_libretro.so.gz` | Cannonball | Non-commercial | https://github.com/libretro/cannonball |
| `cap32_libretro.so.gz` | Amstrad - CPC/GX4000 (Caprice32) | GPL-2.0-or-later | https://github.com/libretro/libretro-cap32 |
| `dinothawr_libretro.so.gz` | Dinothawr | Non-commercial | https://github.com/libretro/Dinothawr |
| `dosbox_pure_libretro.so.gz` | DOS (DOSBox-Pure) | GPLv2 | https://github.com/schellingb/dosbox-pure |
| `ecwolf_libretro.so.gz` | Wolfenstein 3D (ECWolf) | BSD|LGPL | https://github.com/libretro/ecwolf |
| `fbneo_libretro.so.gz` | Arcade (FinalBurn Neo) | Non-commercial | https://github.com/libretro/FBNeo |
| `fceumm_libretro.so.gz` | Nintendo - NES / Famicom (FCEUmm) | GPL-2.0-or-later | https://github.com/libretro/libretro-fceumm |
| `freechaf_libretro.so.gz` | Fairchild - ChannelF (FreeChaF) | GPLv3 | https://github.com/libretro/FreeChaF |
| `freeintv_libretro.so.gz` | Mattel - Intellivision (FreeIntv) | GPLv2+ | https://github.com/libretro/FreeIntv |
| `fuse_libretro.so.gz` | Sinclair - ZX Spectrum (Fuse) | GPLv3 | https://github.com/libretro/fuse-libretro |
| `gambatte_libretro.so.gz` | Nintendo - Game Boy / Color (Gambatte) | GPL-2.0-only | https://github.com/libretro/gambatte-libretro |
| `gearcoleco_libretro.so.gz` | Coleco - ColecoVision / ADAM (Gearcoleco) | GPLv3 | https://github.com/drhelius/Gearcoleco |
| `genesis_plus_gx_libretro.so.gz` | Sega - MS/GG/MD/CD (Genesis Plus GX) | Non-commercial | https://github.com/libretro/Genesis-Plus-GX |
| `gong_libretro.so.gz` | Gong | GPL v3 | https://github.com/libretro/gong |
| `gw_libretro.so.gz` | Handheld Electronic (GW) | Zlib | https://github.com/libretro/gw-libretro |
| `handy_libretro.so.gz` | Atari - Lynx (Handy) | Zlib | https://github.com/libretro/libretro-handy |
| `hatari_libretro.so.gz` | Atari - ST / STE / TT / Falcon (Hatari) | GPL-2.0-or-later | https://github.com/libretro/hatari |
| `jaxe_libretro.so.gz` | CHIP-8/S-CHIP/XO-CHIP (JAXE) | MIT | https://github.com/kurtjd/jaxe |
| `lowresnx_libretro.so.gz` | LowRes NX | zlib | https://github.com/timoinutilis/lowres-nx |
| `lutro_libretro.so.gz` | Lua Engine (Lutro) | MIT | https://github.com/libretro/libretro-lutro |
| `mednafen_ngp_libretro.so.gz` | SNK - Neo Geo Pocket / Color (Beetle NeoPop) | GPL-2.0-or-later | https://github.com/libretro/beetle-ngp-libretro |
| `mednafen_pce_fast_libretro.so.gz` | NEC - PC Engine / CD (Beetle PCE FAST) | GPLv2 | https://github.com/libretro/beetle-pce-fast-libretro |
| `mednafen_supergrafx_libretro.so.gz` | NEC - PC Engine SuperGrafx (Beetle SuperGrafx) | GPL-2.0-or-later | https://github.com/libretro/beetle-supergrafx-libretro |
| `mednafen_vb_libretro.so.gz` | Nintendo - Virtual Boy (Beetle VB) | GPL-2.0-or-later | https://github.com/libretro/beetle-vb-libretro |
| `mednafen_wswan_libretro.so.gz` | Bandai - WonderSwan/Color (Beetle Wonderswan) | GPL-2.0-or-later | https://github.com/libretro/beetle-wswan-libretro |
| `melonds_libretro.so.gz` | Nintendo - DS (melonDS) | GPL-3.0-or-later | https://github.com/libretro/melonDS |
| `mgba_libretro.so.gz` | Nintendo - Game Boy Advance (mGBA) | MPL-2.0 | https://github.com/libretro/mgba |
| `mrboom_libretro.so.gz` | Mr.Boom (Bomberman) | MIT | https://github.com/libretro/mrboom-libretro |
| `mupen64plus_next_libretro.so.gz` | Nintendo - Nintendo 64 (Mupen64Plus-Next) | GPLv2 | https://github.com/libretro/mupen64plus-libretro-nx |
| `neocd_libretro.so.gz` | SNK - Neo Geo CD (NeoCD) | LGPLv3 | https://github.com/libretro/neocd_libretro |
| `np2kai_libretro.so.gz` | NEC - PC-98 (Neko Project II Kai) | MIT | https://github.com/libretro/NP2kai |
| `nxengine_libretro.so.gz` | Cave Story (NXEngine) | GPLv3 | https://github.com/libretro/nxengine-libretro |
| `o2em_libretro.so.gz` | Magnavox - Odyssey2 / Philips Videopac+ (O2EM) | Artistic License | https://github.com/libretro/libretro-o2em |
| `openlara_libretro.so.gz` | Tomb Raider (OpenLara) | 2-clause BSD | https://github.com/libretro/OpenLara |
| `pcsx_rearmed_libretro.so.gz` | Sony - PlayStation (PCSX ReARMed) | GPLv2 | https://github.com/libretro/pcsx_rearmed |
| `picodrive_libretro.so.gz` | Sega - MS/GG/MD/CD/32X (PicoDrive) | MAME | https://github.com/libretro/picodrive |
| `pokemini_libretro.so.gz` | Nintendo - Pokemon Mini (PokeMini) | GPL-3.0-or-later | https://github.com/libretro/PokeMini |
| `potator_libretro.so.gz` | Watara - Supervision (Potator) | Public Domain | https://github.com/libretro/potator |
| `ppsspp_libretro.so.gz` | Sony - PlayStation Portable (PPSSPP) | GPLv2 | https://github.com/hrydgard/ppsspp |
| `prboom_libretro.so.gz` | Doom (PrBoom) | GPLv2 | https://github.com/libretro/libretro-prboom |
| `prosystem_libretro.so.gz` | Atari - 7800 (ProSystem) | GPL-2.0-or-later | https://github.com/libretro/prosystem-libretro |
| `puae_libretro.so.gz` | Commodore - Amiga (PUAE) | GPL-2.0-only | https://github.com/libretro/libretro-uae |
| `px68k_libretro.so.gz` | Sharp - X68000 (PX68k) | Custom Non-Commercial | https://github.com/libretro/px68k-libretro |
| `quasi88_libretro.so.gz` | NEC - PC-88 series (QUASI88) | BSD 3-Clause and MAME non-commercial | https://github.com/libretro/quasi88-libretro |
| `reminiscence_libretro.so.gz` | Flashback (REminiscence) | GPLv3 | https://github.com/libretro/REminiscence |
| `sameduck_libretro.so.gz` | Mega Duck / Cougar Boy (SameDuck) | MIT | https://github.com/LIJI32/SameBoy/tree/SameDuck |
| `scummvm_libretro.so.gz` | ScummVM | GPL-3.0-or-later | https://github.com/libretro/scummvm |
| `snes9x_libretro.so.gz` | Nintendo - SNES / SFC (Snes9x) | Non-commercial | https://github.com/libretro/snes9x |
| `stella2014_libretro.so.gz` | Atari - 2600 (Stella 2014) | GPLv2 | https://github.com/libretro/stella2014-libretro |
| `theodore_libretro.so.gz` | Thomson - MO/TO (Theodore) | GPLv3 | https://github.com/Zlika/theodore |
| `tic80_libretro.so.gz` | TIC-80 | MIT | https://github.com/nesbox/TIC-80 |
| `tyrquake_libretro.so.gz` | Quake (TyrQuake) | GPL-2.0-or-later | https://github.com/libretro/tyrquake |
| `uzem_libretro.so.gz` | Uzebox (Uzem) | MIT | https://github.com/libretro/libretro-uzem |
| `vecx_libretro.so.gz` | GCE - Vectrex (vecx) | GPLv3 | https://github.com/libretro/libretro-vecx |
| `vice_x64_libretro.so.gz` | Commodore - C64 (VICE x64, fast) | GPLv2 | https://github.com/libretro/vice-libretro |
| `vice_xvic_libretro.so.gz` | Commodore - VIC-20 (VICE xvic) | GPLv2 | https://github.com/libretro/vice-libretro |
| `virtualjaguar_libretro.so.gz` | Atari - Jaguar (Virtual Jaguar) | GPLv3 | https://github.com/libretro/virtualjaguar-libretro |
| `wasm4_libretro.so.gz` | WASM-4 | ISC | https://github.com/aduros/wasm4 |
| `x1_libretro.so.gz` | Sharp X1 (X Millennium) | BSD | https://github.com/libretro/xmil-libretro |
| `xrick_libretro.so.gz` | Rick Dangerous (XRick) | GPLv3 | https://github.com/libretro/xrick-libretro |

## Making a release

`tools/make-engine-release.sh` in the Optic Retro source builds `engine/release/`. It gzips
RetroArch, fetches every core the app's console list needs from the buildbot, and writes
`engine.json`. The release is then uploaded here as the latest GitHub release, and the app
reads `releases/latest/download/engine.json`.

## Licence of this repo

The text and `engine.json` in this repo are MIT. Every binary keeps its own licence, listed above.
