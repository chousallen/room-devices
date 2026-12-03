# room-devices – facts for future work

Pi: Raspberry Pi 4B, Ubuntu Server 22.04 (kernel 5.15 raspi), boots from a USB **HDD** (`/dev/sda`).
No desktop. User `sallen` has `Linger=yes`, so PipeWire user services run without a login.
Laptop: `sallen@192.168.0.193`, Ubuntu 24.04, GNOME 46 Wayland, PipeWire 1.0.5, on Wi-Fi.
Large files on the laptop go under `/media/sallen/SSD-Programs/` (root disk is nearly full).

## Audio (PipeWire 1.0.7 from ppa:pipewire-debian/pipewire-upstream + stock WirePlumber 0.4.8)
- The PPA upgrade (0.3.48 -> 1.0.7) went through `apt-get install pipewire pipewire-pulse
  libspa-0.2-bluetooth pipewire-audio-client-libraries gstreamer1.0-pipewire pipewire-alsa` with
  no removals; WirePlumber 0.4.8 keeps working with it (the PPA has no wireplumber for jammy).
  Rollback: `build/out/pre-ppa/packages.txt` + `ppa-purge`. Realtime still comes via RTKit
  (thread `pw-data-loop` at RR 20); `ps -eLo cls,rtprio,comm` shows the main thread as TS.
- Laptop -> Pi audio is **PipeWire RTP**, not the pulse tunnel: laptop `module-rtp-sink`
  (`laptop/pi-speaker-rtp.conf` in its own process `pi-speaker-rtp.service`, unicast S16BE to UDP 46000) -> Pi `module-rtp-source` in
  its own process, user unit `rtp-speaker.service` running `pipewire -c rtp-speaker.conf`.
  It must start *after* WirePlumber has the ALSA sink: loading rtp-source from the main
  daemon's `pipewire.conf.d` fails at boot with "stream error: no node available" and the
  module is gone (UDP port never opens). `sess.latency.msec = 200` (100 dipped 3x/2 min on
  Wi-Fi; 200 zero). `sess.ignore-ssrc = true` so laptop restarts keep working.
- **The laptop sender lives in its own process and exists only while the Pi is reachable.**
  `module-rtp-sink` creates and `connect()`s its UDP socket once at module load; after the laptop
  changes network (eduroam -> home) the socket keeps the old source address, every `sendmsg()` fails
  at *debug* log level only, the node stays "running", the sink stays IDLE, and the Pi gets zero
  packets. Nothing in the journal. So the sender is user unit `pi-speaker-rtp.service`
  (`pipewire -c pi-speaker-rtp.conf`, `laptop/`), not enabled at login; the 10 s user timer
  `pi-speaker-watch` starts it only while NetworkManager connection `sallen-router` is active *and*
  `ping 192.168.0.101` answers, stops it otherwise, and restarts it when the socket's local address
  (`ss -uanpH | grep :46000`) differs from `ip route get 192.168.0.101` src. While the sink is gone the
  *configured* default output is rewritten to another sink (seen: `sink-sunshine-stereo`) and is not
  restored by itself; the watch script restores `pi_speaker` as default only if it was the default
  when it stopped the sender. History: `journalctl --user -t pi-speaker-watch`.
  `audio.position = [ FL FR ]` is required in the rtp-sink args: without it the sink's channel map is
  `aux0,aux1` and GNOME Settings' speaker test shows no channel buttons. Pi-side check:
  `sudo tcpdump -ni eth0 udp port 46000` shows ~100 pkt/s (1932 B) while audio plays.
- The pulse tunnel (laptop 1.0.5 `module-pulse-tunnel`/`module-tunnel-sink`) was abandoned:
  once its buffer drifted it underflowed **every 2 s** (`mod.pulse-tunnel: underflow`), against
  both the 0.3.48 and the 1.0.7 server, with 0 % loss / 3 ms RTT. Only latency_msec=400
  (~150 ms real buffer) was gap-free. Details kept below for reference.
- **The bcm2835 jack cannot run at small periods.** With the graph at 256 frames (5 ms) the sink
  logged ~50 xruns/min (`pw-top` ERR 65 -> 1750 in 30 min) and *every* source stuttered; the
  pulse tunnel's server-side queue then filled to `maxlength` 4 MB = ~21 s of delay. Triggers:
  Moonlight's audio stream (asks 256) or any pulse client, because 0.3.48 floors the graph
  quantum to a power of two (a 480-frame request becomes 256). Fix: `default.clock.min-quantum
  = 1024` (+ `pulse.min.req/quantum = 1024/48000`); measured zero xruns at 1024 under 4x CPU
  load, and 3 in 2 min (all when streams joined) with Moonlight + RTP + a local tone. Moonlight's
  "Audio packet queue overflow" was 0/2 min at both 512 and 1024 once CPU pressure was normal; the
  bursts seen at 1024 coincided with PipeWire restarts. Live check: `pw-metadata -n settings 0`
  (a PipeWire restart resets live metadata to the config) / `pw-top` ERR column (cumulative).
- `apt update` was needed first: the universe index was missing, so `wireplumber`,
  `pipewire-pulse` etc. showed "Candidate: (none)".
- Both bcm2835 ALSA cards get the *same* `node.name`/`device.name`; match on
  `api.alsa.card.name` ("bcm2835 Headphones", "bcm2835 HDMI 1").
- `["node.disabled"] = true` in a WirePlumber 0.4.8 alsa rule breaks routing for *all*
  streams ("no node available"). Use `["device.disabled"] = true` on the device instead.
- `pipewire-pulse.conf.d/*.conf` fragments did **not** override `pulse.properties` in 0.3.48
  (a full `pipewire-pulse.conf` copy was needed). With 1.0.7 the drop-in
  `pipewire-pulse.conf.d/20-network.conf` works and the full copy must be **removed**, or it
  overrides the 1.0 default config.
- RTKit refused realtime for the headless user (no local seat). Fixed with a polkit `.pkla`
  allowing `org.freedesktop.RealtimeKit1.*` for `sallen` (`pi/etc/polkit-1/`).
- Laptop side: a static `libpipewire-module-pulse-tunnel` entry in `pipewire.conf.d` fails at
  laptop boot if the Pi is unreachable (needs `flags = [ nofail ]` or laptop audio breaks) and
  never retries; it also vanishes when the Pi reboots. So the tunnel is created by
  `laptop/pi-speaker-watch` (systemd user timer, every 20 s) via
  `pactl load-module module-tunnel-sink ... latency_msec=80`. pipewire-pulse splits module
  arguments on whitespace regardless of quoting, so `sink_properties=device.description=` cannot
  contain spaces (hence "Room-speaker-Pi"). `latency_msec=N` gives the Pi a tlength of only
  ~0.375·N (80 -> 30 ms, 200 -> 75 ms, 400 -> 150 ms; module halves it, the 0.3.48 server trims
  more). Below ~150 ms real buffer the laptop logs `mod.pulse-tunnel: underflow` every 2–50 s
  = audible gaps, with 0 % loss / 3 ms RTT on the LAN. 400 ms is the first clean value. Count
  gaps on the laptop with `journalctl --user -u pipewire-pulse -o cat | grep -c underflow`; the
  Pi-side mixer xruns are the ERR column of `pw-top` (cumulative since node start). The module's
  "failed to connect: Bad state" was the Pi-side `node.disabled` routing bug, not network.

## Bluetooth
- Phone→Pi (A2DP source, SBC) gaps only at distance/in a pocket while the Pi mixer shows zero
  xruns: radio link margin (onboard antenna shared with Wi-Fi, wlan0 stays connected by user
  choice). Fixes are physical: keep the phone near, or a USB Bluetooth dongle (in use since 2026-09-11,
  next bullet). Not a buffer issue.
- **Speaker adapter since 2026-09-11: TP-Link UB500 Plus** (Realtek RTL8761BU, USB `2357:0604`, firmware
  `rtl_bt/rtl8761bu_fw.bin` + `_config.bin` from jammy's linux-firmware, loads with no errors; full-speed
  USB, on the USB 2.0 hub port `1-1.3`). The onboard Broadcom radio is removed with `dtoverlay=disable-bt`
  (`pi/etc/config.txt`, replaces the old `dtparam=krnbt=on`), so the dongle is the only adapter (`hci0`
  after a reboot). Pairings live under `/var/lib/bluetooth/<adapter MAC>/` and cannot move between
  adapters: the phone and laptop were re-paired to `58:04:4F:D8:12:75`; the old onboard entries under
  `D8:3A:DD:78:3B:0F/` are dead. `pi/bin/bt-speaker-setup` (ExecStartPre of `bt-agent.service`) picks
  the adapter whose sysfs device path contains `/usb` and configures it over D-Bus
  (`busctl set-property org.bluez /org/bluez/hciN org.bluez.Adapter1 Alias|Discoverable|Pairable|Powered`);
  one-shot `bluetoothctl <cmd>` acts on the *first-listed* controller, which with two adapters was the
  dongle by accident. `/sys/class/bluetooth/` also holds `hciN:M` entries for open connections, so globs
  for adapters must skip names with `:`. History: `hciuart`/`hciattach` failed ("Initialization timed
  out") on this board; `dtparam=krnbt=on` (kernel `hci_uart`+`btbcm`) was the fix until the dongle.
  `hciuart.service` stays disabled; pi-bluetooth's `bthelper@hci0` logs "Dependency failed" at boot and
  never runs - harmless. `btusb` USB autosuspend is left at default (`power/control=auto`): during the
  10 min test the dongle stayed `active` and no stutter was seen, so nothing was added.
- **JLab Play headphones as a second output (2026-10-25).** `51-a2dp-sink.lua` has `bluez5.roles = [ a2dp_sink a2dp_source ]`
  (sink only before: the Pi then could not send audio to headphones; `bluetoothctl show` lists "Audio Source" only with
  `a2dp_source`). JLab MAC `67:89:66:37:3C:18`, paired + trusted, sink `bluez_output.67_89_66_37_3C_18.a2dp-sink`, codec AAC.
  Switch with `pi-audio-out jack|jlab|status` (`pactl set-default-sink`; `wpctl set-default` needs the node id, which changes
  every WirePlumber restart). Every stream without a fixed target, including the laptop RTP receiver, follows the default; `jlab` also sets the JLab to 100 % (it connects at 50 %).
  The JLab connects only on `jlab` (since 2026-11-05): it is kept `Blocked` in bluez (blocked = it cannot connect when
  switched on, and bluez's policy plugin stops its 7 reconnect tries after a link loss). `jack` blocks it (= disconnects),
  `jlab` unblocks it first, and user unit `jlab-guard.service` (`pi-audio-out watch`, `gdbus monitor` on the device) blocks it
  and sets the jack as default after any other disconnect (power off, range). Match `'org.bluez.Device1'` in that monitor:
  `org.bluez.MediaControl1` also sends `'Connected': <false>` during every normal connect. Block keeps the link key; unblock +
  `Device1.Connect` right after works. Untrusting it would not help: `bt-agent` approves every `AuthorizeService`.
  `bluetoothctl --timeout N <cmd>` always waits the full N s (bluez 5.64 shell.c), so the script uses
  `busctl call ... org.bluez.Device1 Connect` (returns at once: ~2-3.5 s success, ~1 s failure).
  The jack (`priority.session = 2000`) wins when no default is configured.
- **JLab while connected to another device (multipoint):** it has 4 A2DP endpoints, 1+3 SBC and 2+4 AAC, one pair per
  connected source; Discover reports the other device's pair as "In use". bluez 5.64 (and master, checked 2026-11-05) takes
  remote endpoints from its cache (`/var/lib/bluetooth/<adapter>/cache/<mac>` `[Endpoints]`, `LastUsed=07:02` first) without
  checking that flag, so it sends Set Configuration to endpoint 2, gets `SEP_IN_USE (0x13)`, and drops the link
  (`br-connection-create-socket`). Not the link mode: the ACL came up fine with `ACCEPT CENTRAL`. bluez re-reads that cache
  file at every new connection, so `pi-audio-out jlab` deletes the `[Endpoints]` section (sudo) before connecting; bluez then
  rediscovers, skips in-use endpoints, picks 4. Measured: 3 of 3 connects while the laptop held the JLab, Pi stays CENTRAL.
- **WirePlumber 0.4.8 removes the Bluetooth A2DP sink endpoint whenever no logind session of `sallen` is
  *active*** (`scripts/monitors/bluez.lua`: monitor created only on `logind get-state == "active"`; with
  `Linger=yes` and no SSH login the state is "lingering"; the Moonlight tty8 session counts as "online", not
  active). Symptom: the phone connects/plays only while someone is SSHed in; `bluetoothd` logs
  `Endpoint registered/unregistered` at exactly the `systemd-logind` New/Removed session times, and
  `bluetoothctl show` loses the "Audio Sink" UUID. Fix: `pi/config/wireplumber/bluetooth.lua.d/52-headless-no-logind.lua`
  redefines `bluez_monitor.enable()` without `load_optional_module("logind")`. Check it is in effect:
  `grep -c logind /proc/$(systemctl --user show -p MainPID --value wireplumber)/maps` prints 0.
- Any WirePlumber restart kills the RTP receiver stream in `rtp-speaker.service` ("stream error: no
  node available", the module is gone, but the process and the unit stay `active`, UDP 46000 closed).
  Since 2026-09-10 the unit has `PartOf=wireplumber.service` + a 30 s wait loop for the speaker node
  in ExecStartPre, so it restarts with WirePlumber (tested: `systemctl --user kill -s KILL wireplumber`
  -> receiver back with packets in < 10 s). Quick check when the laptop plays and nothing is heard:
  `ss -uanpH | grep :46000` (must show the pipewire socket) and `journalctl --user -u rtp-speaker`.
  On 2026-09-10 17:48 WirePlumber died of an external SIGKILL (no OOM, no sudo, nothing in the
  journal); sender unknown.

## Display
- `/boot/firmware/config.txt` needs `dtoverlay=vc4-kms-v3d` (in a `[pi4]` block); without it
  there is no `/dev/dri` and nothing but the text console can draw.
- `config.txt` has **no inline comments**: text after `dtoverlay=name` becomes part of the name and
  the overlay is silently skipped. Comments go on their own line.
- **Overlay order matters**: `dtoverlay=` lines must come *after* `dtparam=audio=on`. Putting
  the KMS overlay in the first `[pi4]` block (above the dtparams) made the "bcm2835 Headphones"
  ALSA card disappear entirely (no `/proc/device-tree/soc/audio`). See `pi/etc/config.txt`.
- HEVC: `dtoverlay=rpivid-v4l2` loads `rpivid_hevc` (`/dev/video19`), but jammy's GStreamer 1.20
  `v4l2codecs` plugin registers **0 elements** on this kernel (stateless HEVC support arrived in
  GStreamer 1.22), so **no HEVC hardware playback on the Pi**; play HEVC via Moonlight instead.
  H.264 (`/dev/video10`, `v4l2h264dec`, stateful) works: 1080p30 @ 8 Mbps plays at 30 fps with
  no drops via `kmssink`; a 27 Mbps 1080p60 clip drops ~10% (decoder/copy limit).
- Moonlight (Cloudsmith 6.1.0 jammy arm64) on this Pi: decoder `h264_v4l2m2m` on `/dev/video10`,
  "DrmRenderer", NV12 drm_prime zero-copy. Its bundled FFmpeg probes `hevc_v4l2request` and falls
  back to H.264. Stream settings live in `~/.config/Moonlight Game Streaming Project/Moonlight.conf`
  `[streaming]`; the `stream` CLI ignores them and defaults to 720p, so `moonlight-stream.service`
  passes flags: 1920x1080, **60 fps, 50000 kbps**. Smooth 60 fps needs the local build's Pi FFmpeg fork (zero-copy, below); with it the Pi renders 60/60 frames, 0 drops, render thread ~2% CPU. History: 30 fps/35000 until 2026-09-08; 60 fps/50000 on stock FFmpeg jittered (rendered only ~30/60) until the fork build 2026-09-09. At 60 fps with the DrmRenderer Moonlight uses ~1 core total (PacerRender thread ~50 %), CPU pressure `some` avg60 ~11-14 %, zero decode queue overflows after the first 15 s; laptop encodes with `h264_vaapi` (Intel VCS ~15 %, sunshine ~25 % CPU). Measured glass-to-glass delay at 1080p60/50000 (phone photos of laptop + monitor showing `laptop/latency-clock.html`, 10 shots, 2026-09-09): typically 83 ms (5 frames), range 67-101 ms. Sharpness
  needs the laptop panel set to 1920x1080 too, or Sunshine downscales 1200→1080 and blurs text.
- Only one process can own the display (DRM master) at a time: `pi-player.service` and `moonlight.service`
  carry `Conflicts=`. Exception since 2026-11-06: `moonlight-stream` (tty2) and `pi-dashboard` (tty1, ~/Dashboard)
  run side by side and take turns through VT switching (both VTs VT_PROCESS); Ctrl+Alt+F1 / F2 in
  `pi-console-keys`; the player's `ExecStopPost=+systemctl start moonlight` needs the `+`
  (root) prefix or it fails with "Interactive authentication required".
- **`Conflicts=` gives no ordering.** A unit that conflicts with the menu must also list it in
  `After=` (`moonlight-stream.service`, `pi-player.service` do), or systemd starts it while the menu
  is still exiting; Qt opens `/dev/dri/card0` in the first ~100 ms, gets a non-master fd, and DRM
  master is never handed over. Symptom: unit `active`, `pi-screen status` fine, monitor frozen,
  `journalctl _COMM=moonlight-qt` loops "Video decode unit queue overflow" / "Waiting for IDR frame"
  every 0.5 s. `pi-screen restart` hit it every time (ExecStopPost had just relaunched the menu, which
  ignores SIGTERM for ~6 s while starting). The `drmModeObjectSetProperty(...) failed: 13` lines are
  *not* the tell: they also appear in every working run (connector properties this kernel rejects).
- The DrmRenderer test decode for `h264_v4l2m2m` sometimes fails with "Resource temporarily
  unavailable" and Moonlight falls back to `SdlRenderer` (opengles2 copy path, main thread ~50-90 %
  CPU) for that whole session. Before 2026-09-07 this hit ~1 in 7 sessions; on 2026-09-07 all 4 runs
  fell back (cause not found; the picture works, only CPU is higher). Unrelated to the race above.
  Check with `journalctl _PID=$(systemctl show -p MainPID --value moonlight-stream) -o cat | grep Chose`.
- Refresh rates: Pi HDMI mode is exactly 60.000 Hz (148.5 MHz / 2200x1125; the monitor EDID's only
  1080p detailed timing). Laptop panel modes: 1920x1200@60.002 (preferred), 1920x1200@59.950,
  1920x1080@59.934 (no 1080p@60.000). At 1080p the two clocks slip one frame every ~15 s.
- Sunshine video RTP (src port 47998 -> random Pi port): 12 B RTP header + 4 reserved B, then
  NV_VIDEO_PACKET; `frameIndex` is at UDP-payload offset 20 (Ethernet frame offset 62). Grouping a
  tcpdump by it gives frames/s, per-frame size and arrival jitter (measured: 60.1 fps, stdev 1.35 ms).
  A period-5 pattern in frame sizes = 24 fps video content (2-3-2-3 cadence on a 60 Hz desktop).
  Moonlight prints no per-session frame stats to the journal (the unit kills it, so the destructor's
  "Global video stats" line never appears); the overlay does not work on DRM either.
- Moonlight logs go to the journal by process (`journalctl _COMM=moonlight-qt`), not the unit.
- Moonlight's performance overlay (Ctrl+Alt+Shift+S) does **not** work with the DRM renderer on
  the Pi (known upstream limitation); keyboard input itself is forwarded fine.
- **`--frame-pacing` is a no-op with the DRM renderer.** moonlight-qt only has a vsync source on Windows
  and Wayland (pacer.cpp: "Platforms without a VsyncSource will just render frames immediately");
  on bare KMS each frame is shown at the first vblank after decode because `drmModeSetPlane()` blocks
  (maintainer, issue #1514). So display timing = arrival + decode time quantised to 60 Hz; when that
  phase drifts near a vblank boundary, frames alternate slots (repeat + skip) = visible jitter on
  60 fps motion (testufo.com), while the same monitor fed directly from the laptop is smooth.
  Measured 2026-09-09: Sunshine stamps frames at a free-running 60.000 Hz (RTP ts, 90 kHz, +-0.3 ms);
  network jitter to the Pi stdev 1.7 ms, p99 +-4 ms, max 7 ms; Wi-Fi ping max 28 ms/600.
  **Fixed 2026-09-09 with a local build** (`moonlight-qt-pi` 6.1.0-ubuntu2204pi6, `/usr/local/bin/moonlight-qt`;
  both units point there; the Cloudsmith `moonlight-qt` is removed by `Conflicts:`). Patches in `build/patches/`:
  0001 `DrmVsyncSource` (IVsyncSource that blocks in `drmWaitVBlank()` on the CRTC of the connected connector,
  selected for `SDL_SYSWM_KMSDRM`; log line "DrmVsyncSource: pacing to vblank of CRTC 94 (pipe 3)"; thread
  `PacerVsync`); 0002 skips `*_cuvid` decoders (jammy libavcodec 4.4 segfaults in `avcodec_open2()` when
  libnvcuvid is missing, seen with gdb) and accepts `*_v4l2m2m` when the one-frame test decode yields
  EAGAIN/EOF (FFmpeg 4.4's wrapper never outputs the tiny test frame, even after draining; this was the
  old "Test decode failed: Resource temporarily unavailable" -> SdlRenderer fallback, now gone); 0003 periodic video
  stats log (`MOONLIGHT_STATS_INTERVAL`); 0004 CLI `stream` mode quits on errors instead of an (invisible) dialog.
  Build facts: jammy's SDL 2.0.20 KMSDRM cannot start ("Failed loading udev_device_get_action ...
  undefined symbol: _udev_device_get_action", libsdl-org/SDL#4879) so the Dockerfile builds SDL 2.32.10 +
  SDL_ttf 2.24.0 statically (`Libs.private` folded into the .pc files because qmake calls pkg-config
  without `--static`); `CONFIG+=disable-libvdpau disable-x11 disable-wayland` (vdpau.cpp uses SDL x11
  fields unguarded). Package deps needed `libva-wayland2`, `libfreetype6`, `libudev1`. Rollback:
  `sudo apt-get install ./<cloudsmith moonlight-qt_6.1.0-4_arm64.deb>` (apt-get download moonlight-qt)
  and ExecStart back to `/usr/bin/moonlight-qt` in both units. Run a candidate binary under gdb with the
  units stopped before installing: `pi-screen stop; sudo systemctl stop moonlight; QT_QPA_PLATFORM=eglfs
  ... gdb -batch -ex run -ex bt --args <bin> stream ...` (crashes here cost the screen otherwise).
  Vendor-build comparison, main thread CPU: SdlRenderer fallback ~63 %, DrmRenderer ~15-18 %.
  Objective smoothness check: phone-record testufo.com on the monitor at 60 fps, then
  `tools/ufo-step-analysis.py record.mp4` (per-frame UFO step: repeats/doubles; a 59 fps phone adds ~1
  double/s). Before the fix (pacer on but SdlRenderer fallback, 2026-09-09 03:09): 20.7 % repeated frames,
  9.7 % double steps.
  **Remaining bottleneck (measured 2026-09-09 with the 0003 stats log, MOONLIGHT_STATS_INTERVAL=5):**
  the pacer works but the Pi renders only ~30 of 60 fps (stats: received/decoded 302/5s = 60, rendered
  133-181, pacerDropped 120-170, netDropped 0). Render-thread gdb stacks are in `DrmRenderer::mapSoftwareFrame`
  -> `memcpy` (a 1080p NV12 CPU copy per frame) + blocking `drmModeSetPlane`, > 16.7 ms/frame, so half the
  frames are dropped = the residual jitter. Cause: the h264_v4l2m2m *drm_prime* (zero-copy) hwaccel path
  fails its 1-frame test decode (EAGAIN "Resource temporarily unavailable" on jammy FFmpeg 4.4), so Moonlight
  uses the non-hwaccel v4l2m2m decoder that outputs software NV12. DrmRenderer *does* have a zero-copy import
  (drm.cpp:1126, `drmPrimeFDToHandle` when frame->format==DRM_PRIME) - it's just not being fed drm_prime frames.
  **Solved 2026-09-09 (pi8 build) by replacing the FFmpeg.** Root cause: jammy's stock FFmpeg 4.4 h264_v4l2m2m
  advertises no hwaccel and only outputs software NV12 (`ffmpeg -h decoder=h264_v4l2m2m` shows no hw config;
  a CLI decode picks `capture=YU12`), so DrmRenderer always took the copy path. The `build/Dockerfile` now
  builds the **jc-kynesim/rpi-ffmpeg fork** (branch `dev/6.1.1/rpi_import_1`) which adds an AV_PIX_FMT_DRM_PRIME
  (dma-buf) output for v4l2m2m - the same FFmpeg Raspberry Pi OS ships. Configure:
  `--enable-shared --enable-gpl --enable-v4l2-request --enable-libdrm --enable-libudev --enable-sand
  --disable-mmal --disable-vaapi --disable-vdpau --disable-programs --disable-doc --disable-encoders
  --disable-muxers` (v4l2-request REQUIRES libudev-dev, or configure errors). It installs to /usr/local
  (soname libavcodec.so.60, distinct from jammy's .so.58 - they coexist); Moonlight links it via pkg-config
  after purging jammy's libav*-dev, and carries `-rpath /usr/local/lib`. package.sh ships the fork's
  libav*/libsw* .so into the deb's /usr/local/lib with a postinst `ldconfig`; deb is ~16 MB (vs ~9). With the
  fork the render thread hands drm_prime frames straight to drmModeSetPlane (no mapSoftwareFrame/memcpy),
  render-thread CPU ~2% (was ~50%), and 1080p60 renders 60/60 with 0 drops. Verify zero-copy: gdb the
  PacerRender thread - it must NOT be in `DrmRenderer::mapSoftwareFrame`/memcpy.
    Abandoned alternatives: PR moonlight-qt#1139 "minimum-latency" (timer release, not vblank-locked), a Wayland
  kiosk compositor (cage) for WaylandVsyncSource.
- Monitor: ASUS VY229HE (IPS, 75 Hz, HDMI). Direct laptop->monitor mirroring runs at 75 Hz.
- Mirroring latency was caused by CPU starvation on the Pi, not the network (RTT ~3 ms):
  `/proc/pressure/cpu` some ~50 %, "Audio packet queue overflow" in Moonlight's log. Fixes:
  `Nice=-10` in `moonlight*.service`, laptop Wi-Fi power save off
  (`/etc/NetworkManager/conf.d/wifi-powersave.conf`), `app-net-monitor --interval 30`
  (drop-in in `pi/etc/systemd/app-net-monitor.service.d/`; 5 s cost ~65 % of a core).
- Do not `systemctl restart moonlight-stream`: its ExecStopPost starts the menu unit, which
  `Conflicts=` the queued stream start and cancels it. Use `pi-screen stop` then `start`
  (`pi-screen restart` does this).
- `cmdline.txt` has `video=HDMI-A-1:1920x1080@60D` so HDMI0 is treated as connected even when
  the monitor is off/asleep (the monitor is shared with the laptop). HDMI0 = port next to USB-C.
- Moonlight: the Cloudsmith `moonlight-qt` jammy arm64 package is Qt 6 and does **not** pull
  in a platform plugin; install `qt6-qpa-plugins` (eglfs, eglfs_kms). Ubuntu-on-Pi is
  unsupported upstream. A Qt 5 build from source (`build/Dockerfile`, arm64 emulation on the
  laptop, ~10 min) is the fallback: `build/out/moonlight-qt-pi_*.deb`.
- `moonlight.service` needs `XDG_RUNTIME_DIR=/run/user/1000` or it has no sound.
- **Scene-change blur (2026-10-13): Sunshine on Intel always uses a one-frame VBV.** `src/platform/linux/vaapi.cpp`
  sets `rc_buffer_size = bit_rate / fps` + VBR for every Intel GPU (and AV1), regardless of `vaapi_strict_rc_buffer`
  (that key only matters on other vendors). At the 39 Mbps Sunshine actually uses for a 50000 kbps client that is
  ~81 kB per frame. Measured with `tools/stream-frame-sizes.py` (bytes per `frameIndex` from a Pi-side
  `tcpdump -w` of `udp and src port 47998`): after a full-screen change the encoder sends ~4 frames at 75-132 kB,
  then every identical frame is 7.0 kB forever — the Intel LP (low-power) encoder never refines a still picture,
  so the first frames after a window switch are the final quality until something moves. Sunshine sent 60 fps
  of 7 kB frames while a full-screen photo sat still (KMS capture has no damage check), so `minimum_fps_target`
  is irrelevant here.
  Patch `laptop/sunshine-patches/0003-vaapi-rc-options.patch` adds `vaapi_vbv_frames` (VBV size in frames,
  default 1), `vaapi_rc_mode` (0 auto = VBR for 1 frame / CBR for more, 1 VBR, 2 CBR) and `vaapi_low_power`
  (-1 auto, 0 full encoder, 1 LP; vainfo lists both EncSlice and EncSliceLP for HEVC on the Iris Xe). New keys
  must also be added to `config.html`, `configs/tabs/encoders/VAAPIEncoder.vue`, `locale/en.json` and
  `docs/configuration.md`, or the build's `ConfigConsistencyTest` fails. Build: `sunshine-build/build3.sh` on the
  laptop (same Docker recipe, tag `sunshine-vbv-build`), output `sunshine-vbv-2026.1013.*.deb` (the "2026.1013" prefix
  is hard-coded in build3.sh; only the time part changes); the installed build carries patches 0001+0002+0003.
  Since 2026-12-04 the Dockerfile's `--step=validation` fails (`appstreamcli validate`: screenshot URL on
  app.lizardbyte.dev returns 404, exit 3); the local `docker/sunshine-24.04-nocuda.dockerfile` has that step removed
  (metadata lint only). Install over SSH: `sudo apt-get install ./<deb>` (no password needed), then
  `systemctl --user daemon-reload`. Sunshine's own log is `~/.config/sunshine/sunshine.log`, not the journal.
  Measured at 39 Mbps, bytes of the first frame after a full-screen change / total over the next 8 frames:
  LP 1-frame VBV (stock) 132 kB / ~400 kB; LP VBV 4, 8 or 16 + VBR all ~360 kB / 500-900 kB (the LP encoder's
  ceiling, VBV size beyond 4 changes nothing); full encoder + VBV 8 + VBR 425 kB / ~1 MB spread over ~8 frames
  (it keeps refining for 130 ms), 60 fps with 0 drops on the Pi. CBR (the `vaapi_rc_mode = 0` auto choice for
  VBV > 1) pads every frame to a constant 101 kB = 49 Mbps on a still screen, and the padding is inside the slice
  data, not 0xFF filler NALs: the CBR frames zlib-compress to 14 % of their size (real picture frames to 100 %),
  so CBR does not refine either — always set `vaapi_rc_mode = 1` (or 3). Still frames stay 4-7 kB in every VBR
  variant: no mode of this encoder refines a still picture; only the first frames after a change count. The video
  RTP payload is plain HEVC on the LAN (NAL start codes visible), so such payload checks work on a pcap.
  Round 2 (5 Mbps stress test still "hung" blurry; dense-text 1080p test images via `eog -f`, Pi-side capture):
  at 5 Mbps the first text frame is 46 kB (VBV 8, VBR) and nothing refines. Patch 0003 also adds `vaapi_max_qp` /
  `vaapi_min_qp` (ffmpeg qmin/qmax -> driver min_qp/max_qp) and `vaapi_rc_mode = 3` (CQP, uses `qp`). iHD honours
  `max_qp`, but as a ceiling it makes the encoder re-encode the desktop at ~30 Hz forever: 35 Mbps average with
  `vaapi_max_qp = 20`, 17 Mbps with 24, on an almost still screen — rejected. CQP is clean: still frames 4 kB,
  a full-screen text change arrives at full quality within 8 frames (~3.5 MB in 130 ms at qp 20-22, 0 drops),
  5.5 Mbps average on the test; sustained noise-like 1080p60 video costs ~60 Mbps at qp 22 (0 netDropped over
  Wi-Fi). The client `--bitrate` is ignored in CQP. CQP qp 22 was the config 2026-10-13 .. 2026-12-04 (build
  2026.1013.034356); replaced by QVBR, see "Live result" below. The 1-frame-VBV / VBR findings above still describe modes 0-2.
  Measure a config: `tcpdump` on the Pi while `eog -f <image>` opens/closes on the laptop
  (`XDG_RUNTIME_DIR=/run/user/1000 WAYLAND_DISPLAY=wayland-0`), then `tools/stream-frame-sizes.py`.
  A Sunshine Docker build on the laptop (load average ~26) starves Sunshine's capture/encode threads: the Pi
  received 46 fps with 39 gaps > 25 ms per 8 s (motion visibly trembles, like before the vsync pacer); it
  recovers by itself when the compile ends. `nice` on `docker build` does not help (the compilers run under
  dockerd as root) — rebuild while no stream is running.
  Restarting `sunshine` more than ~3 times in a minute trips systemd's start limit (`start-limit-hit`, unit
  shows failed, Moonlight gets ConnectionRefused): `systemctl --user reset-failed sunshine && systemctl --user start sunshine`.
- **Moonlight CPU on the Pi (zero-copy HEVC 1080p60, CQP qp 22; per-thread `/proc/<pid>/task/*/stat` over 60 s, 2026-12-04):**
  still desktop (4 Mbit/s): 0.29 core total (main 8 %, FFDecoder 8 %, AudioDec 5 %, PacerRender 4 %, VideoRecv 1 %).
  Worst-case motion (laptop `mpv --fs "av://lavfi:testsrc2=s=1920x1080:r=60,noise=alls=12:allf=t"`): **238 Mbit/s,
  20,800 pkt/s** on eth0 (CQP has no bitrate cap), 0.62 core (VideoRecv 28 %, ~85 % of it kernel time; FFDecoder 13 %),
  whole Pi 90 % busy. Moonlight showed only ~35-40 fps (netDropped 100-157 frames per 5 s) **although all 60 fps reached
  the Pi**: a 10 s `tcpdump -s 96` on eth0 had every frameIndex (step 1 only) and 7 missing RTP sequence numbers in 198k
  packets; Pi UDP `RcvbufErrors` 357/min. The loss is the **HEVC hardware decoder falling behind**: Moonlight's
  "Average decoding time" went 4.7 ms (still) -> 81 -> 169 ms, then "Video decode unit queue overflow" (moonlight-common-c
  drops the queue, sends "IDR frame request", discards frames while "Waiting for IDR frame"); moonlight-qt counts those
  discards as netDropped, so **netDropped is not proof of network loss** - check frameIndex/RTP seq in a capture
  (RTP seq = big-endian u16 at UDP payload offset 2). FFDecoder CPU was only ~13 %, so it is decoder throughput, not CPU.
  The Pi already runs ~70-86 % busy without a stream (Seafile, fileserver, MariaDB, python services, dashboard).
- **Pi 4 HEVC hardware decoder throughput (rpivid via the fork's v4l2-request hwaccel, stream stopped, 2026-12-04):**
  1080p60 HEVC Main 8-bit, testsrc2 + `noise=alls=12:allf=t` (worst case), x265 ultrafast, no B-frames, 10 s clips;
  decoded as fast as possible, frames `drm_prime`. Mbit/s -> fps (ms/frame): 18 -> 152 (6.6), 35 -> 116 (8.6),
  53 -> 89 (11.2), 70 -> 76 (13.2), **102 -> 60 (16.7)**, 134 -> 53 (19.0), 204 -> 42 (23.7). So ~100 Mbit/s of noise-like
  content is the 60 fps limit; time per frame grows with frame size (~5 ms + ~0.045 ms/kB). CPU 1.4-2.5 ms/frame.
  Software decode (4 threads) of the 18 Mbit/s clip: 71 fps at 42 ms CPU/frame (~2.5 cores) - not an option.
  Recipe: encode clips on `mks_server` (24 cores, 74 s for all; the Pi's x265 needs ~6 min per 4 s clip); benchmark =
  small C program linked to `/usr/local/lib` libav* (decoder `hevc`, `av_hwdevice_ctx_create(AV_HWDEVICE_TYPE_DRM)`,
  `get_format` -> `AV_PIX_FMT_DRM_PRIME`). The fork ships no headers: sparse-clone `jc-kynesim/rpi-ffmpeg`
  `dev/6.1.1/rpi_import_1` (libavcodec/libavutil/libavformat; must match libavcodec 60.31.102, the fork adds SAND pixel
  formats) and write `libavutil/avconfig.h` (`AV_HAVE_BIGENDIAN 0`, `AV_HAVE_FAST_UNALIGNED 1`) yourself.
  **Same test with clips from the laptop's own encoder** (`hevc_vaapi`, `-low_power 0 -rc_mode CQP`, `-bf 0`, = Sunshine's
  settings; 10 s, in `/media/sallen/SSD-Programs/hevc-bench/` on the laptop): qp 22: 74.5 Mbit/s -> 83 fps (12.1 ms),
  91.5 -> 72.5 (13.8), 107.6 -> 59.4 (16.8); qp 23/24/26: 77 -> 74.5, 88 -> 68, 98 -> 62.4. So with Sunshine's encoder the
  60 fps limit is **~100-105 Mbit/s**, the same as the x265 clips; qp itself changes little at equal Mbit/s.
  **30 min real-time soak at 91.5 Mbit/s** (the qp 22 clip looped, fed at 60 fps, stream off, 03:04-03:34): 108000 frames in,
  108000 out, every 10 s window 60 fps (first window 59.5 = start-up), feed->frame delay 13.6 ms average (window averages
  13.5-14.1), worst single frame 102 ms only in the first window (later <= ~30 ms), 37.5-43.3 C, `get_throttled` 0x0,
  hevc clock 500 MHz throughout. Tool: `hevcpace` (same fork-linked C program, absolute 1/60 s schedule).
  Rate vs grain is a cliff, not a slope: at qp 22, `noise=alls=5` -> 42 Mbit/s, `alls=6` -> 128 (luma-only `c0s=6:c0f=t`
  -> 91); qp 28 -> 129, qp 30 -> 27 Mbit/s with alls=12.
- **Capping the rate while keeping qp-22 quality: QVBR works on the iHD full encoder (offline ffmpeg test, 2026-12-04).**
  `hevc_vaapi -low_power 0 -rc_mode QVBR -global_quality 22 -b:v 80M -maxrate 80M -bufsize 10667k` (VBV = 8 frames):
  heavy grain 80 Mbit/s (CQP 22: 339), first frame 836 kB then median 132 kB, p99 326 kB; light grain 59 (CQP 42), no
  grain 25 (CQP 23). Dense-text full-screen switch (drawtext, 2 screens): first frame 763 kB then ~1 kB, PSNR 48.4 dB vs
  CQP 22's 680 kB / 46.0 dB. **The VBV size decides it:** with `-bufsize` = 2 frames (bitrate/30) both QVBR and VBR
  collapse to 14 Mbit/s on heavy grain; 8 frames hits 80; 1 s (80000k) overshoots to 85-87 with 1-1.8 MB frames.
  **In Sunshine since 2026-12-04** as `vaapi_rc_mode = 4` (patch 0003; see "Live result" below).
  **User requirement (2026-12-04): constant latency, no per-frame bursts** - so QVBR/VBR bursts are not acceptable.
  `-max_frame_size` (bytes) is rejected in CQP ("Max frame size is invalid in CQP rate control mode") and makes VBR/QVBR
  collapse on heavy grain (10-20 Mbit/s at limits 190-400 kB, any bufsize). **CBR 80M + `-bufsize 1333k` (1 frame) +
  `-max_frame_size 190000` gives every frame exactly 166 kB** (grain 79 Mbit/s; still screen also 166 kB = padding) and
  it does refine text: PSNR after a dense-text switch 21.9 dB (1st frame), 42.7 (+0.1 s), 51.1 (+0.25 s) vs CQP 22's
  45.2/46.0. CBR without `max_frame_size` sends a 485 kB first frame. 166 kB/frame decodes in ~12.5 ms on the Pi.
  QVBR 22 + `-b:v 45M -maxrate 90M -bufsize 1500k -max_frame_size 187500`: light grain identical to CQP 22 (42 Mbit/s,
  PSNR 35.8), every frame <= 182 kB, but heavy grain settles at a steady 18-19 kB/frame = 11 Mbit/s (PSNR 29.6 vs CQP 22's
  35.0); no near-empty frames, so it is not a skip/panic pass. `-qmax 26/30/34` changed nothing (byte-identical output;
  FFmpeg's debug log shows no max-QP line). Driver source (intel-media-24.1.0, `CodechalEncHevcStateG12` = HEVC EncSlice on
  TGL): max frame size goes only to the BRC kernel (`DW16_UserMaxFrameSize`); CQP disables BRC (`IsRateControlBrc`), so
  the driver cannot cap frame size in CQP even if FFmpeg allowed it. BRC/MBENC kernels are binary blobs.
  QVBR 22, `-b:v 90M -maxrate 90M`, no `max_frame_size`, `-bufsize` = N x 1500k: heavy grain 18-19 Mbit/s for N = 2-4,
  31 for N = 5, 89 for N = 6 and 8 - but PSNR only 29.7 -> 30.7 dB (noise does not compress; any 90 Mbit/s cap costs
  ~4-5 dB vs CQP 22's 339 Mbit/s, the "collapse" only ~1 dB). Light grain 58-59 Mbit/s, 36.0 dB (= CQP 22) for every N.
  Text switch: N <= 4 caps the first frame at ~413 kB (35 dB, 45 after 0.1 s); N >= 5 sends ~762 kB (48 dB at once).
  **The VBV is not strict**: with N = 6/8 the worst N-frame sum is 1290/1125 kB and 1681/1500 kB, and 74-87 windows per
  3 s exceed it throughout the run (not only the first keyframe), i.e. up to ~15 % over.
  Moonlight 6.1.0 `Pacer::handleVsync` (pacer.cpp): at each vblank shows the oldest queued frame, keeps a frame-drop
  target of 3 while any queue length in the last 500 ms was <= 1, else 1; a late frame = repeat of the previous picture,
  then queued frames are dropped to return to minimum latency. So it gives constant rate, not constant delay.
  **The heavy-grain collapse is the full encoder's BRC only, not the driver as a whole.** Full encoder (`-low_power 0`)
  + `max_frame_size` stays at 10-11 Mbit/s with QVBR or VBR, 1- or 8-frame VBV, full initial fullness
  (`-rc_init_occupancy`), `-async_depth 1`. Low-power encoder (`-low_power 1`) does not collapse: VBR 90 + limit +
  1-frame VBV = 52 Mbit/s (8-frame VBV: 75), but the limit is not strict (1 of 180 frames at 196-205 kB; LP QVBR ignores
  `max_frame_size`, 255 kB). Quality on heavy grain is ~30 dB in every variant (full+limit 29.6, LP VBR 30.0, full QVBR
  89 Mbit/s 30.7): the 90 Mbit/s cap dominates. LP VBR + limit text switch: 17 / 34 dB (+0.1 s) / 51 dB end; LP QVBR
  text stays at 39 dB (no refinement). `hevc_qsv` failed to open with both `-init_hw_device qsv=hw:/dev/dri/renderD128`
  and `qsv=hw@va` ("Error setting child device handle: -17"); not pursued (Sunshine on Linux uses VAAPI).
  **The "collapse" is an intermittent BRC fault, not a rule** (full encoder, QVBR 22, `-maxrate 90M -bufsize 1500k`,
  `-max_frame_size 187500`, 3 s testsrc2 + `noise=alls=N:allf=t`): normally hard content settles at the **average target
  `-b:v`** (45M -> 93 kB/frame), not at maxrate. Average kB/frame by `-b:v` (rows) x grain (6 8 10 11 12 13 14 16 20):
  20M: all 40-41; 30M: all 61-62; 37M: 77 except 26/51/41 at grain 12-14; 45M: 93 except 23/40/40 at 12-14; 56-90M: faults
  at most levels (18-82). So keep the average frame <= ~1/3 of `max_frame_size`. Limit sweep at 45M: 60-187.5 kB fault,
  250-800 kB fine; maxrate, bufsize, `-rc_init_occupancy` barely matter. `-b:v 30M` vs 45M (PSNR): grain 3 39.0/39.0,
  grain 5 35.7/35.8 (CQP 22 35.8 at 42 Mbit/s), grain 8 32.6/32.8, grain 12 29.9/29.6 (45M faulted), grain 16 27.9/28.0,
  text switch 19/36/44 vs 19/41/45 dB (1st frame / +0.1 s / end). No frame ever exceeded `max_frame_size` in any run.
  **User metric (2026-12-04): settling time** = time after a full-screen switch until PSNR is within 0.5 dB of CQP 22's
  PSNR for the same frame and stays there (`settle.sh` in `/media/sallen/SSD-Programs/hevc-bench/` on the laptop: dense
  text and two `/usr/share/backgrounds` photos, switching every 1 s). QVBR `global_quality 22` settles 1.6-1.8 dB *below*
  CQP 22 forever ("never"); **QVBR quality 18 = CQP 22's level** (text +0.2, photos +0.5 dB). Photos: 0 ms (frames <= 75 kB,
  never limited). Text, quality 18 + limit 187.5 kB, by `-b:v`: 15M 316-366 ms, 20M 233-266, **25M 200-216**, 30M 183-200
  (but grain 12 faults again: 24 kB/frame), 45M 266-300 (faults at 12-14). **q18 + 25M: no fault at any grain 6-20
  (49-51 kB/frame)**; same PSNR as CQP 22 up to ~25 Mbit/s of need (grain 3 39.0/39.0, grain 5 35.7/35.8), heavier content
  held at 24 Mbit/s (grain 6 34.5 vs 35.7, grain 8 32.6 vs 35.5).
  Text settling vs `-b:v` (q18, limit 187.5 kB) is **not monotonic**: 25M 200-216 ms, 30M 183-200, 35M 150-183, 40M
  200-300, 45M 266-300, 60M 250-283, 90M 216. The first frame after a switch is ~131-135 kB at every target (below the
  limit), so the BRC, not `max_frame_size`, sizes it; later frames reach 177-187 kB.
  Limit x target grid (q18, `limitgrid.sh` on the laptop; fault = grain 6-20 avg frame < 70 % of target): 187.5 kB: 25M ok
  (text 200-216 ms), 30M/35M 1 fault, 45M 4. **220 kB: 25M, 30M, 35M fault-free; 35M settles text in 166 ms on all 5
  switches, max frame 195 kB**; 45M 2 faults. 250 kB: 25M/30M ok (30M: 2 of 5 switches "never"), 35M/45M 1 fault, 45M text
  never settles. Grain-8 PSNR 32.6-32.8 dB in every cell (CQP 22: 35.5 at 221 Mbit/s): more average rate buys ~nothing on grain.
  Allowed limit for "delay steps by at most one refresh": decode ~5 ms + 0.045 ms/kB, so <= ~250 kB (<= 16.7 ms per frame).
  300 kB limit (q18): 25M no fault, text 150 ms on all switches, max frame 289 kB, 7 frames > 260 kB (decode > 16.7 ms)
  but never two in a row; 30M/35M/45M no grain fault but text **never** settles to within 0.5 dB of CQP 22; 60M 3 faults.
  So 300 kB buys one frame (17 ms) of text settling over 220 kB/35M at the cost of 2-refresh delay steps.
  Queue simulation on the encoded frame sizes (send 1.5 ms + 0.027 ms/kB, decode 5 ms + 0.045 ms/kB, both serial; worst
  extra delay vs a 20 kB frame; text / photo / grain 8 / 12 / 20): CQP 22 +56 ms on text (19 frames > 16.7 ms late) and
  unbounded on grain (backlog of seconds); 187.5 kB/25M 11.4 / 4.0 / 11.0 / 6.8 / 5.5 ms; **220 kB/35M 11.9 / 4.0 / 10.7 /
  12.6 / 11.0 ms, never > 16.7 ms**, although its largest 2- and 3-frame sums reach 310 and 417 kB; 300 kB/25M and /35M up
  to 19.5 ms (5 text frames > 16.7 ms late).
  **N-frame check** (decoder 100 Mbit/s = 208.3 kB per 16.7 ms; N = smallest reserve with every N consecutive frames
  <= N x 208.3 kB over text, photo, grain 6-20; `n2grid.sh`, q18, limit 187.5-400 kB x target 25-45M): best worst text
  settling with N <= 2 is **220 kB / 35M: 166 ms on all 5 switches, N = 1, 0 grain faults** (max 1/2/3-frame sums
  195/310/417 kB). Next: 187.5/35M 183 ms (N 1, 1 fault), 220/45M 183 (N 2, 2 faults), 250/35M 183 worst / 133 best
  (N 2, 1 fault), 280/30M 200 (N 2, 0). Limits >= 300 kB need N = 3 or more and mostly never settle; 250-280 kB with
  30-45M partly never settle.
  **Live result (2026-12-04, installed build 2026.1013.061828, `laptop/sunshine/sunshine.conf`):** patch 0003 adds
  `vaapi_rc_mode = 4` (QVBR) and `vaapi_quality` (global_quality), `vaapi_bitrate` / `vaapi_maxrate` (kbps; average /
  ceiling, override the client bitrate), `vaapi_max_frame_size` (bytes; every mode except CQP); VBV = `vaapi_vbv_frames`
  x maxrate / fps. Config: q18, 35000 / 90000, VBV 1 frame (1.5 Mbit), 220000 B. Sunshine logs "Using QVBR quality 18,
  35000/90000 kbps, VBV 1 frame(s) = 1500000 bits, max frame 220000 B". Sunshine bundles FFmpeg **8.1.1** (build-deps),
  not the 6.1.1 used offline; its vaapi_encode QVBR/max_frame_size handling is the same. Pi capture, 15 s per case,
  `tools/stream-frame-sizes.py --data-only` (HEVC bytes; the wire carries ~20 % more FEC), max 1/2/3-frame sums:
  text switches 191/312/387 kB, 8 Mbit/s; photos 56 kB; grain 8 and 12 35-36 Mbit/s, <= 186/252/337 kB; still 1.4 kB.
  No queue overflow, netDropped 0, decode 4-9 ms (CQP grain: 81-169 ms). **Grain 16 and 20 collapse live every run**
  (12 and 9-10 Mbit/s, ~20 kB/frame) although the 3 s offline clips did not; the laptop then needs 20-27 ms per frame
  ("Host processing latency", grain 8: ~10 ms). Cause not checked (differences: FFmpeg 8.1.1, `async_depth 1`, no
  periodic keyframes, continuous run); accepted by the user. Text switches: host latency up to 24-28 ms, Moonlight
  pacerDropped 6-8 per 5 s (1-2 per switch = the one-refresh delay step). Live test script: play PNGs / lavfi noise
  with `mpv --fs` over SSH (`XDG_RUNTIME_DIR=/run/user/1000 WAYLAND_DISPLAY=wayland-0`), `tcpdump -s 96` on the Pi.
  Screen-to-screen delay with this config (2026-12-04 06:41-06:42, 10 phone photos of laptop panel + Pi monitor showing
  `laptop/latency-clock.html`; laptop ms minus monitor ms, newest of the two overlapped frames): 7 photos 33-35 ms
  (2 frames), 2 photos 50 ms (3 frames, both 30 s later = the 59.934/60.000 Hz phase slip), 1 photo 116 ms where the
  page itself skipped ~4 rAF ticks (frame counter +3, so 50 ms by frames). The 2026-09-09 figure (83 ms) was H.264 /
  old pacing, so not a like-for-like baseline. Moonlight's own sum (host 6 + network 1 + decode 4 + queue 9 + render
  17 ms) is ~37 ms. Read the green frame counter as well as the ms: a page stall shows as ms per frame >> 16.7. Phone
  rolling shutter (monitor above the laptop in the frame) may bias by up to ~10 ms; direction not checked.

## Commands
- Pi audio state: `wpctl status`, `pactl list sink-inputs`, `journalctl --user -u wireplumber`.
- `pi-cast` serves laptop files with a byte-range capable Python server; `python3 -m http.server`
  has no Range support and GStreamer's `souphttpsrc` refuses MP4 without it. Port 8765.
- YouTube via `pi-play`/yt-dlp (2026.08) fails: "No supported JavaScript runtime" (needs deno) and
  `-g` single-file formats top out at 360p; proper support would need deno + a two-stream
  (video+audio) GStreamer pipeline. Not done.
- Rebuild Moonlight on the laptop:
  `cd /media/sallen/SSD-Programs/room-devices-build && docker build --platform linux/arm64 -t moonlight-pi-build . && docker run --rm --platform linux/arm64 -v $PWD/out:/out moonlight-pi-build`
  Copy `build/Dockerfile`, `build/package.sh`, `build/patches/` there first; `-e PKG_REV=ubuntu2204pi2`
  names the .deb. **arm64 containers fail with `exec /bin/sh: no such file or directory` while Waydroid
  is running**: its Android init registers binfmt entries `arm64_exe`/`arm64_dyn` (interpreter
  `/system/bin/houdini64`, exists only inside the Android container) that shadow `qemu-aarch64`
  (binfmt_misc tries the newest entry first). Fix for the build:
  `for e in arm64_exe arm64_dyn; do echo 0 | sudo tee /proc/sys/fs/binfmt_misc/$e; done`, re-enable
  with `echo 1` afterwards (Waydroid needs them for arm apps). Check: `docker run --rm --platform
  linux/arm64 ubuntu:22.04 uname -m` prints `aarch64`.

## Sunshine / Moonlight pairing (laptop)
- `sunshine --creds USER PASS` writes credentials, but the running service must be
  restarted before the web UI/API stops redirecting to `/welcome`.
- Headless pairing from the Pi: `QT_QPA_PLATFORM=offscreen moonlight-qt pair <laptop> --pin 4321`
  in the background, then `curl -k -u USER:PASS -X POST https://<laptop>:47990/api/pin -d '{"pin":"4321","name":"sallen-pi"}'`.
  The pair command hangs after success (kill it); `moonlight-qt list <laptop>` confirms.
- Web UI credentials are in `build/out/sunshine-creds.txt` on the Pi (not committed).

## Bluetooth speaker: range and stationary mutes (measured 2026-09-10)
- The Pi sits in a **metal heatsink case (top/bottom blocks, open sides), kept for cooling**. The Pi 4
  antenna is a PCB slot at the display-connector corner, under the block: dominant range loss, accepted.
  No board mod (external antenna). **Superseded 2026-09-11 by the TP-Link UB500 Plus USB dongle** (see
  the Bluetooth section above); the measurements below describe the onboard radio and are kept as history.
- **Dongle test 2026-09-11 23:00-23:11 (phone still, < 1 m, aptX, onboard radio powered off, USB autosuspend
  at default):** 626 s, no missing second, no second below 40 pkt/s, steady 66-70 pkt/s. Failed Contact
  Counter (HCI `0x05 0x0001`) stayed 0. From 23:06:51 the laptop also paired and streamed (~109 pkt/s, SBC)
  at the same time with no gaps on either link. The phone's AFH map excluded channels 10-47 (2412-2449 MHz,
  Wi-Fi channels 1-6), i.e. a 2.4 GHz network was present during the test (Wi-Fi channels 1 and 4 visible).
  Realtek-specific: `hcitool lq` always returns 0 (not implemented) and `hcitool rssi` reports real dBm
  (-4 to -36, median about -16) instead of Broadcom's "0 = golden range", so the old lq recipe does not
  apply; use the packet-gap count and the Failed Contact Counter.
- Onboard Wi-Fi is **on again** since 2026-09-11 (Bluetooth no longer shares its antenna): `disable-wifi`
  removed from `pi/etc/config.txt`, `nmcli radio wifi on` live; autoconnect did not fire by itself, an
  explicit `nmcli con up netplan-wlan0-sallen-router` did (5 GHz ch 161, -45 dBm, 192.168.0.138 next to
  eth0 192.168.0.101, route metric 600 vs 100). History: it was off 2026-09-10/11 because, while on but
  *not associated*, NetworkManager ran a full 2.4+5 GHz scan (2.8 s) every 120 s (`iw event -t`) on the
  shared antenna; a 5 min `btmon` capture showed no packet loss across three scans, so the scans were not
  the multi-second mutes.
- **60 min capture 2026-09-10 11:14-11:55 (phone still, < 1 m, streaming over Wi-Fi):** packets from
  the phone stop for 1-4 s in clusters (11:36:08-11:37:28: nine gaps) and then arrive in a burst (up to
  358 pkt/s = the "jump"). Every multi-second gap falls inside a period where `hcitool lq` had collapsed
  (205 -> 4 within 30 s, `rssi` still 0); bad periods lasted 11:36-11:43 and 11:52-11:55, good periods
  had only isolated 1 s hiccups. None of the 30 Wi-Fi scans lined up with a gap, and this Claude session
  was idle during the worst cluster. **Two kinds of gap, told apart by the AVDTP signalling channel**:
  gaps preceded by a phone-sent SUSPEND (signal id 0x09) and ended by START (0x07) are the music app
  pausing (track change / rebuffer, 2-6 s, 3-4 per 30 min, happen with headphones too); gaps with *no*
  SUSPEND are radio stalls. The 11:36-11:37 cluster (six gaps) had no SUSPEND and coincided with the lq
  collapse = radio. Recipe: `btmon -T -r cap.btsnoop | awk '/^[<>] ACL Data/{ts=$NF;d=$1}
  /Channel: 64 len/{w=1;next} w{if($1~/^[0-9a-f][0-9a-f]$/)print substr(ts,1,12),d,$1,$2,$3; w=0}' |
  awk '$5=="09"||$5=="07"'` (channel 64 was the AVDTP signalling CID in both captures; check yours).
- **Router 2.4 GHz switched off (user, 2026-09-10 ~14:15):** 39 min captured (14:19-14:58): zero radio
  stalls, every gap was an app SUSPEND/START, lq never below 130 (medians 135-197, no collapse). With
  2.4 GHz on, 41 min had two lq-collapse episodes and one radio-stall cluster. Strong indication that
  2.4 GHz Wi-Fi traffic in the room was the interferer and the Pi (antenna under the heatsink) the only
  victim; headphones on the same phone were fine. Not yet proven over a longer period.
- Ruled out for the stationary mutes: CPU load (4 cores burned, `pw-top` ERR stayed 0 on the bluez
  source and the ALSA sink; PipeWire data threads are RR 20), Bluetooth UART overruns
  (`/proc/tty/driver/ttyAMA` shows none), USB 3 HDD noise (190 MB/s raw read: `hcitool lq` 205 -> 197),
  Bluetooth firmware (`BCM4345C0 003.001.025 build 0370`, newer than the Cypress fix 0339), Wi-Fi NVRAM
  (`btc_mode=1` + Cypress params already), laptop Moonlight traffic (laptop is on 5 GHz ch 161).
- `hcitool lq <phone>` (255 best, updates every ~5 s) is **bimodal** with the phone still < 1 m away:
  minutes at 175-215, minutes at 9-55, while `hcitool rssi` stays 0 (= strong level). Low quality at
  strong level = bit errors from interference, not distance. The phone side is *not* the weak link: the
  same phone, same desk, same Wi-Fi streaming feeds Bluetooth headphones with no dropouts. So the Pi's
  receiver is what fails: thin margin (antenna under the heatsink block) plus 2.4 GHz noise near it.
  Candidates still untested, each needs a 10 min `hcitool lq` log on/off with the phone still:
  HDMI output / Moonlight (cheap HDMI cables radiate broadband noise; `pi-screen stop` vs start),
  the USB 3 HDD and its cable (minor at strong signal), the monitor itself, a microwave oven
  (episodes lasted 3-7 min).
- Measurement recipes: link quality loop `hcitool lq $P; hcitool rssi $P` each second (Broadcom only, see
  the dongle note above; add `-i hciN` when more than one adapter exists). Packet rate from the phone:
  `sudo btmon [-i hciN] -w cap.btsnoop`, then `tools/btsnoop-gaps.py cap.btsnoop` prints, per ACL
  connection handle, the pkt/s distribution, missing seconds and seconds below 40 pkt/s (aptX: 66-70 pkt/s
  of dlen 660; a mute = missing/low seconds). It reads btmon's monitor format (datalink 2001, opcode 5 =
  ACL RX) directly, because `btmon -T -r` abbreviates the handle to "H.." when stdout is not a wide tty
  (also under `script`/a pty it crawled at a few KB/min on a 48 MB file). **Do not pipe live `btmon` to
  grep**: stdout is block-buffered (lost on timeout). Do not `pkill -f` a pattern that appears in your
  own command line.
- Codec: phone negotiates **aptX** (`api.bluez5.codec` on the bluez_input node). libspa-bluez5 1.0.7 has
  `bluez5.codecs` (e.g. `"[ sbc ]"`) but no SBC bitpool cap.

## SSH exposure
- The router forwards TCP 22 from the internet to the Pi (brute-force probes arrive on eth0, ~900/day
  from one host on 2026-09-10). sshd reads `sshd_config.d/*.conf` in name order and the **first** value
  of a keyword wins: `50-cloud-init.conf` (`PasswordAuthentication yes`) beats
  `60-cloudimg-settings.conf` (`no`), so password login was effectively on. `pi/etc/ssh/sshd_config.d/
  10-hardening.conf` sorts first (`PermitRootLogin no`; root has an empty authorized_keys). Check the
  effective values with `sudo sshd -T | grep -E 'passwordauth|permitroot'`; `sshd -t` then
  `systemctl reload ssh` applies without dropping sessions. Keys in `~/.ssh/authorized_keys`: the
  laptop (chouallenno@gmail.com) and the Pi itself. Tailscale is also up (100.111.120.67).


## Bluetooth speaker: what the Pi records when the phone drops out (checked 2026-09-11 23:50)
- **Nothing, unless `btmon` is running.** For a 5 min dropout reported by the user, the Pi had zero kernel,
  bluetoothd, PipeWire or WirePlumber lines; `pw-top` ERR stayed 0 on the bluez source and the ALSA sink
  (missing radio packets are not xruns); `/proc/pressure/cpu` avg300 was 5 %; `hciconfig` RX/TX errors 0.
  Only a capture at the time of the event can tell an app SUSPEND/START pause from a radio stall.
- Dongle USB autosuspend (`/sys/bus/usb/devices/1-1.3/power/runtime_suspended_time`, ms): suspends only
  while the phone is connected but idle (593 s of the first 32 min after boot); 0 ms growth during 45 s of
  streaming. So autosuspend can only glitch the start of playback, not a running stream.
- `tools/btsnoop-gaps.py` reports a false "missing seconds" entry when a capture crosses midnight
  (per-second keys are (h, m, s) tuples; the day is not part of the key).
- `sudo iw dev wlan0 scan` while NetworkManager holds wlan0 associated returned nothing, and
  `nmcli dev wifi rescan` produced no `iw event` scan lines either, so "does a Pi Wi-Fi scan next to the
  dongle cause a gap" is untested.
- First undervoltage on this board: `hwmon: Undervoltage detected!` 2026-09-11 23:32:15-19 (4 s), first boot
  with the UB500 dongle + USB HDD; `vcgencmd get_throttled` = 0x50000 (undervoltage + throttling occurred
  since boot). The previous 17 h boot had none.

## Moonlight HEVC log flood (2026-09-11 06:33 -> fixed 2026-09-12 with the pi9 build)
- With the rpi-ffmpeg fork, `hevc_v4l2request` passes its test decode, so Sunshine now streams
  **HEVC Main 10** ("Video stream: 1920x1080 60.00 FPS (Codec: HEVC)", `rpivid_h265_start` in dmesg).
- Cause: the fork's `libavcodec/v4l2_req_hevc_vx.c` (7) and `v4l2_request_hevc.c` (1) have raw
  `fprintf(stderr, "<<< %s...", __func__)` prints, 6 per frame (`start_frame`, `end_frame`, `decode_slice`,
  `frame_post_process`, `alloc_frame`, `free_frame_priv`) = ~360 journal lines/s at 1080p60, a 128 MB user
  journal file every 7 min, journal 3.9 GB, `systemd-journald` ~26 % + `rsyslogd` ~16 % of a core. They bypass
  av_log, so Moonlight's log level cannot filter them. Fix: `build/Dockerfile` seds every `__func__` fprintf
  in those two files into `av_log(NULL, AV_LOG_TRACE, ...)` (a `! grep` guard fails the build if one is left),
  package `moonlight-qt-pi 6.1.0-ubuntu2204pi9` (`build/out/`). Measured after install + `pi-screen restart`:
  12 lines per 5 s in steady state (the 0003 stats block), stream 60/60 rendered, 0 drops.
- What still logs at stream start (~1000 lines in the first 7 s, then stops): moonlight-qt sets
  `av_log_set_level(AV_LOG_DEBUG)` while it probes decoders (ffmpeg.cpp) and back to INFO afterwards, so the
  fork's debug lines (`Buf caps ... insufficient` x420, `probe_video_device`, `Format drm_prime chosen by
  get_format()`, `<<< v4l2_request_hevc_init/uninit` via av_log) appear once per session. The 176 "Could not
  queue DRM page flip (Permission denied)" lines are the menu->stream DRM master handover, unrelated.
- `journalctl` over the flooded boots (before 2026-09-12 00:07) takes minutes (kill with `pkill -x journalctl`,
  never `pkill -f`); filter with `grep -v '<<<'`. Rate check: `journalctl _COMM=moonlight-qt --since -60s -o cat | wc -l` (expect ~144, the
  stats block); a piped `journalctl -f` killed by `timeout` can return nothing, do not count with it.
- Journal capped at 1 GB since 2026-09-12 (`pi/etc/systemd/journald.conf.d/10-size.conf`, `SystemMaxUse=1G`;
  default was 4 GB = min(10 % of /, 4 GB)). Applying it vacuumed 4.1 GB -> 1.0 GB at once; history before
  the cut is gone. rsyslogd keeps a second plain-text copy in `/var/log/syslog` (no size cap, `/etc/logrotate.d/rsyslog` rotates **weekly**,
  4 rotations kept, checked by the daily logrotate.timer) - separate space, not affected by this cap.

## Keyboard/mouse plugged into the Pi, forwarded to the laptop (measured 2026-09-12 00:40-00:50)
- Works with nothing added: while `moonlight-stream` runs, Moonlight (SDL KMSDRM, evdev via udev hotplug) opens
  every `/dev/input/event*` and sends key/button/motion to Sunshine, which injects them on the laptop through
  uinput devices named `Mouse passthrough` / `Keyboard passthrough` (numbers change per connection; look them up
  by name in `/proc/bus/input/devices`). Stream stopped = input dead. Ctrl+Alt+Shift+<key> combos are Moonlight's.
- **Added delay (Pi kernel timestamp -> laptop uinput timestamp, clock offset removed, +-0.5 ms):** mouse buttons
  n=248: median 1.9 ms, p90 2.8, p99 5.0, max 21 ms (same still or moving); keys n=134: median 2.0 ms, p90 3.0,
  two outliers 28/37 ms. Ping Pi->laptop during the run: median 1.5, p99 5.7, max 12.5 ms (laptop on 5 GHz Wi-Fi).
  The outliers are Wi-Fi tail, not the software path. Mouse and keyboard poll at 1 ms (1000 Hz) on both hosts.
- Recipe: `tools/input-latency.py` (stdlib only, same file on both machines; the Pi has no `evtest` and no
  python-evdev). Laptop: `echo` + `capture /dev/input/eventN out`; Pi: `capture`, `probe <laptop> out` (NTP-style
  UDP clock offset, port 46010, offset fitted from the lowest-delay 20 %), then `analyze pi.log laptop.log probe.log
  [--split T]`. Only EV_KEY events are paired (motion is batched by Moonlight). Kernel autorepeat (value 2) exists
  on the Pi side only; Moonlight does not forward it, so `analyze` drops it. Raw logs: `build/out/input-latency-2026-09-12/`.
- Killing the captures: `pkill -f 'input-latenc[y].py'` - a plain `pkill -f input-latency` matched the calling
  shell's own command line and killed it (exit 144).
- Decision 2026-09-12: only the **keyboard** lives on the Pi; the mouse stays on the laptop (short wireless range,
  and pointer motion is the latency-sensitive input).
- **Ctrl+Alt+Fx on the Pi keyboard, since 2026-09-12 (user requirement: stream -> combo controls the laptop; menu ->
  the Pi's text console appears on the monitor).** Background: the kernel applies the keyboard mode of the *foreground*
  VT. SDL (stream) and Qt (menu) put K_OFF only on their own tty8 / tty7, which used to never be foreground (tty1 was),
  so every key also reached the tty1 login prompt (`agetty: checkname failed`, getty restarts) and Ctrl+Alt+Fx switched
  the invisible Pi console *and* was forwarded to the laptop. Now:
  `moonlight.service` has `ExecStartPre=+/usr/bin/chvt 1` (menu on tty1, Ctrl+Alt+F1), `moonlight-stream.service` has `ExecStartPre=+/usr/bin/chvt 2`
  (menu tty1 / stream tty2; both `ExecStopPost=+/usr/bin/kbd_mode -u -C /dev/ttyN` to undo K_OFF if the program died uncleanly), so while either
  runs the kernel ignores Ctrl+Alt+Fx and ordinary keys reach no login prompt. **tty1 and tty2 are inside logind's
  autovt range (1-6), so `getty@tty1/tty2` AND `autovt@tty1/tty2` are masked** (`install.sh`); without that logind
  respawns a login on the menu/stream VT which resets K_OFF, and Ctrl+Alt+Fx switches the Pi console mid-stream (seen
  2026-09-12 02:01: getty@tty2 up, tty2 in Unicode mode). tty7/tty8 (the earlier choice) needed no masking because
  autovt does not cover them. `pi-console-keys.service` (root,
  `pi/bin/pi-console-keys`, stdlib python reading every `/dev/input/event*`, rescans every 2 s for hotplug) is the only
  thing acting on the combo: pi-player active -> nothing; stream active -> see the 2026-10-26 note below; menu active + F2..F6 -> `systemctl stop moonlight`
  then `chvt n` (logind's autovt spawns `getty@ttyn`, fbcon draws the login once Qt released DRM master); nothing
  active + F1 or F7..F12 -> `systemctl start moonlight`. Verified 2026-09-12 01:52 with a uinput virtual keyboard and by the
  user on the real one: menu -> Ctrl+Alt+F3 -> login prompt on the monitor -> Ctrl+Alt+F1 -> menu. Log:
  `journalctl -u pi-console-keys`. A menu stopped this way shows `failed` (moonlight-qt exits 1 on SIGTERM; cosmetic,
  `Restart=on-failure` does not fire after an explicit stop). Check the stream state: `cat /sys/class/tty/tty0/active`
  = tty2 and `kbd_mode -C /dev/tty2` = "unknown mode".
  **Since 2026-10-26 (pi13, user: "like switching windows") the combo stays on the Pi during a stream too.** SDL 2.32
  puts the stream's tty2 in **VT_PROCESS** mode (`VT_GETMODE` on tty2: mode 1, signals 37/38); on VT leave it drops DRM
  master, on return it takes it back (`KMSDRM_ReleaseVT/AcquireVT`), but it never starts a switch itself. So
  `pi-console-keys` does `chvt 3..6` on Ctrl+Alt+F3..F6 while tty2 is in front; the stream keeps running in the background
  (decode continues, `drmModeSetPlane` fails with EACCES = 13). Tested with plain `sudo chvt 3` / `chvt 2` mid-stream on
  pi12: tty3 login drawn, stream picture back on return, 60/60 rendered, no
  reconnect. From the console the kernel itself handles Ctrl+Alt+F2 (back to the stream); F1/F7..F12 make
  `pi-console-keys` `chvt 2` (tty1 would be blank). Patch `0007-pi-vt-switch.patch`: Moonlight drops Ctrl+Alt+F1..F12 instead
  of forwarding it, and logs the EACCES once per run (stock: 60 lines/s while away).
  **Keys typed on a Pi console DID reach the laptop until pi14 (2026-10-28).** SDL 2.32 KMSDRM keeps reading
  `/dev/input/event*` while its VT is in the background (`SDL_EVDEV_Poll` has no VT check, `kbd_vt_update` only acks the
  switch) and posts no focus event, and Moonlight's `handleKeyEvent` has no focus check either. Patch
  `0008-pi-input-only-when-vt-in-front.patch` (pi14): `SdlInputHandler::isOwnVtInFront()` takes the own VT from the minor
  of stdin (`TTYPath=/dev/tty2` in the unit) and asks `VT_GETSTATE` (works unprivileged on the unit's tty); the session
  event loop drops KEYDOWN / TEXTINPUT / mouse motion, buttons, wheel / gamepad / finger-down events while another VT is
  in front. **Key and button releases always pass** so the Ctrl+Alt held during the switch is released on the laptop and
  nothing stays stuck (a release for a key the laptop never saw pressed is harmless). Log lines once per transition:
  "VT 3 in front: input to the host blocked" / "VT 2 back in front: input to the host resumed", and at start
  "Stdin is VT 2: ...". `EVIOCGRAB` in `pi-console-keys` was not an option (an exclusive grab also takes the keys away
  from the console). Check from the laptop: `tools/input-latency.py capture /dev/input/eventN out` on the
  `Keyboard passthrough` uinput device while typing on the Pi console.
  **Same for the dashboard since 2026-10-27:** `pi-console-keys` treats tty1 (dashboard) like tty2 (stream): F3..F6
  -> `chvt n`, cage + cog keep running (same PID across switches). tty1 is in VT_PROCESS mode owned by **logind**
  (`VT_GETMODE` relsig/acqsig 34/35 = SIGRTMIN/+1) because cage's `PAMName=login` session took control, so logind moves
  DRM master; cage's own switching (`cage -s`) is not used. A `chvt` within ~1 s of cage starting killed it
  ("drmAuthMagic failed: Permission denied", "Unable to create the wlroots allocator"; `Restart=` brought it back).
  The dashboard server refuses `/api/blank` with 409 unless tty1 is in front (~/Dashboard), or the 10 min idle blank
  would turn the monitor off under a console.
  Test injector (not in the repo): a 40-line python uinput keyboard (`UI_SET_EVBIT`/`UI_SET_KEYBIT`/`UI_DEV_CREATE`,
  `uinput_user_dev` = 1116 B); uinput is built into this kernel (no module), the listener needs ~2 s to notice the new device.

## Laptop drops off the network while the stream runs (measured 2026-09-12 01:07, `build/out/wifi-drop-2026-09-12/`)
- Last laptop packet T+0; Moonlight's control channel (ENet, 10 s peer timeout) fires at **T+10 s**:
  `Control stream received unexpected disconnect event` / `Connection terminated: -1`, all stream threads are gone
  within 2 s (24 -> 9 threads, UDP sockets closed). During the 10 s the Pi floods the laptop's port 47999 with
  ENet retries (200 -> 800 pkt/s). Until T+10 the monitor holds the last frame.
- **Then the monitor shows the stale Qt page "Starting Desktop..." and nothing else, indefinitely** (before the
  pi10 build). Cause, confirmed in the 6.1.0 source: the `stream` CLI creates `StreamSegue` with `quitAfter: true`;
  `connectionStarted()` hides the Qt window when streaming begins; on an unexpected end `sessionFinished()` opens the
  "Connection terminated / Error code: -1" dialog on that still-hidden window (`window.visible = true` is only in the
  non-`quitAfter` branch) and waits for OK. The dialog is never drawn, the screen keeps the last Qt frame, the process
  idles (8 threads, no log lines), `moonlight-stream.service` stays `active`, the menu never returns, nothing reconnects
  when the laptop is back. Proof in the journal: `sessionFinished()` calls `SdlGamepadKeyNavigation.enable()`, whose
  "Found gamecontrollerdb.txt / Loaded 436 new gamepad mappings" lines appear 1 s after the timeout, then nothing.
  (`Could not set cursor on screen HDMI1: -13` at that moment is a side effect, not the cause.) Recovery was manual:
  `pi-screen restart` (its stop gives exit status 1, unit `failed`, harmless). Same hang class: `pi-screen start` while
  the laptop is unreachable -> "Failed to connect to <pc>" dialog after the 30 s computer seek, nobody clicks OK.
- **Fix: `build/patches/0004-cli-stream-quit-on-error.patch`** (package pi10): in CLI `stream` mode both places log the
  error and `Qt.quit()` instead of opening a dialog, so the unit goes `inactive` and its ExecStopPost brings the menu
  back. Menu (non-CLI) behaviour unchanged. Design decision 2026-09-12: return to the menu, do not auto-retry the
  connection (a retry loop would also run forever after a laptop sleep/shutdown).
  **Measured with pi10 (2026-09-12 01:32):** stream packets blocked at T+0 -> "Connection terminated: -1" at
  T+10 s -> "Quitting after stream error (no dialog in CLI mode)" -> unit `inactive`, menu `active` at T+11 s.
  Launch with the laptop unreachable: "Failed to connect to 192.168.0.193" after 30 s, menu back at T+35 s.
  Logs: `build/out/wifi-drop-2026-09-12/after-fix-pi10/`.
- Reproduce a laptop drop without touching the laptop (SSH from the laptop stays up):
  `sudo iptables -I INPUT -s 192.168.0.193 -p udp --sport 47998:48010 -j DROP` (stream + control channel), remove with
  `-D` after ~15 s. For the launch-failure case add `-p tcp --sport 47984:47990` before `pi-screen start`.
- Recorder used: 1 Hz sampler (unit state, MainPID threads, ping, `ss`), `journalctl -f _COMM=moonlight-qt`,
  `tcpdump -s 120 host <laptop>`; `sampler.sh` is in that directory.
- Moonlight's paired-host list on the Pi (`~/.config/Moonlight Game Streaming Project/Moonlight.conf`, `[hosts]`) had two
  entries for the laptop; the stale one (uuid `E811584E-...`, no apps, no MAC, an earlier Sunshine install) produced
  `Found unexpected PC "sallen-lenovo-ubuntu" looking for "sallen-lenovo-ubuntu"` at every stream start. Removed
  2026-09-12 (backup `build/out/Moonlight.conf.bak-2026-09-12`). Edit that file only with both Moonlight units stopped:
  moonlight-qt rewrites it on exit. Live Sunshine id: `curl -s http://192.168.0.193:47989/serverinfo` (`<uniqueid>`).

## Dashboard (idle screen on the monitor, since 2026-10-10)
- Lives in its own repo `~/Dashboard` (page, `pi-dashboard-server` backend, `pi-dashboard.service` +
  `pi-dashboard-server.service`, the rebuilt `cog` browser package). Read `~/Dashboard/CLAUDE.md` for its facts.
- Integration kept here: `moonlight-stream.service` / `pi-player.service` `ExecStopPost` start `pi-dashboard.service`
  (not `moonlight.service`); `moonlight.service` is disabled, kept as a manual fallback, and `Conflicts=`/`After=`
  `pi-dashboard.service`; `pi-console-keys` `MENU = "pi-dashboard.service"`; `pi-screen status` prints the dashboard
  state. Install order: this repo's `pi/install.sh`, then `~/Dashboard/install.sh`.
- The integration reached `main` on 2026-10-14. On 2026-10-13 a `moonlight-stream.service` installed from a tree without it
  made every stream end on the old Moonlight menu: install the display units only from `main` or a branch based on it.
- `pi-screen stop` / `systemctl stop moonlight-stream` end with `Result=timeout` or `signal` (Moonlight ignores
  SIGTERM, 5 s, then SIGKILL); only `exit-code`/`core-dump` means the stream failed to start (patch 0004).
- Sunshine `/serverinfo` stays `SUNSHINE_SERVER_BUSY` with a `currentgame` id after the Pi client leaves (the
  desktop session stays open; Moonlight resumes it), so BUSY does not mean "another client".

- **Phone needs 2-3 tries to connect (2026-10-26):** the phone is `Trusted: no`, so every connection goes through
  `bt-agent` authorization (`bt-agent: Device: Allen's A55 ... for UUID 0000110d` 20:12:20), then bluetoothd logged
  `SET_CONFIGURATION request rejected: Stream End Point in Use (19)` 20:12:42 and `Refusing unexpected connect`
  20:13:10 before the stream fd came up at 20:13:44 (84 s). Fix applied 2026-10-26 22:0x: `bluetoothctl trust 58:79:E0:BE:D1:5B` (bluez keeps it in
  `/var/lib/bluetooth/<adapter>/<phone>/info`, not in this repo); first-try connects not yet confirmed.
- **Phone stutter with the JLab connected (measured 2026-10-26 20:22-20:41, `btmon` + `tools/btsnoop-gaps.py`):**
  with the phone (Pi = PERIPHERAL, handle 2) and the JLab (Pi = CENTRAL, handle 4) both connected, the dongle runs a
  scatternet; the phone's aptX packet rate fell from 66-70 to 21-32 pkt/s for 16-20 s about every 2-3 min (20:24:19,
  20:26:57, 20:27:28, 20:29-20:30 degraded to 31-39), no AVDTP SUSPEND, no Mode Change, RSSI -5..-15 dBm, Pi->JLab
  TX steady at 47 pkt/s, xruns 0, nothing in any journal. After `bluetoothctl disconnect 67:89:66:37:3C:18`
  (20:30:50): 0 low seconds in 8.5 min; the only hole (20:39:16, 101 s) was a phone-side sniff = app pause. So the
  stutter is the dongle's scatternet scheduling, not interference. aptX A2DP payload has no RTP header (packets start
  `07 13 08 ..`), so RTP sequence counting does not apply; `hcitool rssi` for the JLab returns 0 (not implemented).
  `hcitool con` shows the roles. The phone's AFH map on 2026-10-26 used only 26 of 79 channels (read with
  `hcitool cmd 0x05 0x0006 <handle> 0x00`). **Fixed (live, not yet persistent) 2026-10-26 22:02 by making the dongle
  master on both links:** `hcitool sr <phone> master` is refused by the controller itself (Command Status
  `Role Change Not Allowed (0x21)`), and a Pi-initiated `bluetoothctl connect` still ends PERIPHERAL because the phone
  requests a role switch and the kernel allows it; disabling RSWITCH in the link policy (`hciconfig hci0 lp HOLD,SNIFF,PARK`)
  did not stop that either. What works: `sudo hciconfig hci0 lm master,accept` (kernel `link_mode` HCI_LM_MASTER: no
  role switch allowed in Create Connection / incoming connections answered as central), then disconnect + `bluetoothctl
  connect <phone>` -> `hcitool con` shows CENTRAL for both the phone and the JLab (the JLab connected incoming afterwards
  and the Pi stayed CENTRAL). 6 min capture with the phone streaming aptX and the Pi streaming AAC to the JLab at the same
  time (22:14-22:20): 0 low seconds, the only hole was an AVDTP SUSPEND/START pair (app pause). The link mode is a kernel setting that
  resets with the adapter, so `bt-speaker-setup` (ExecStartPre of `bt-agent.service`) sets it at boot; check with
  `hciconfig hci0 lm` (expect `ACCEPT CENTRAL`). `bluetoothctl connect` to the JLab after a disconnect failed twice with
  `br-connection-page-timeout` (headphones had gone to sleep).
- **Laptop -> JLab sub-second stutters under laptop load (measured 2026-10-26 23:19-23:30).** Pi side clean (0 xruns,
  RTP gaps <= 65 ms against the 200 ms receiver buffer). The laptop's `pi-speaker-rtp` journal showed
  `expected N != timestamp M` (module-rtp audio.c: the sender's stream missed whole graph cycles, diff 128/256/..
  frames; the skipped span is never sent = a hole on the Pi) at ~1/min idle and 27-53/min while a 20-thread Docker
  compile ran (load 27); laptop `pw-top` ERR: spotify 606, pi_speaker 48, sunshine 41, java 26. The sender already runs
  RT (pw-data-loop FF 80), so priority is not the lever; the graph cycle was 240 frames (5 ms, Sunshine's audio capture
  request). Fix: `laptop/pipewire.conf.d/50-min-quantum.conf` (`default.clock.min-quantum = 1024`) +
  `laptop/pipewire-pulse.conf.d/50-min-quantum.conf` (`pulse.min.req/quantum = 1024/48000`), installed by
  `laptop/install.sh`; applied live with `pw-metadata -n settings 0 clock.min-quantum 1024` (no restart). Same build
  still running: 181 misses in the 5 min before, 1 in the 5 min after, all ERR counters frozen. Docker build processes
  are root in `system.slice` (cgroup v2), so `nice`/`renice` from the user cannot rebalance against them.
