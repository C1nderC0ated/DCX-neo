# DCX-neo — Android Optimization Toolkit

<img width="546" height="224" alt="dcx-neo-logo" src="https://github.com/user-attachments/assets/51e15dcb-165e-499a-951a-66c15dc1154e" />

DCX-neo is a Windows batch (`.bat`) front-end for **ADB**. Instead of typing
dozens of `adb shell` commands by hand, you pick options from a text menu and
DCX-neo runs the right performance, battery and diagnostic tweaks for you. It
also covers the SystemUI-Tuner and SetEdit ground without root: status bar,
quick-settings tiles, the volume cap, and a settings explorer with
snapshot/diff, profiles, and live key watch.

> **Developed by AnOrmaluser12 · Updated by S1nt3r**

---

## ⚠️ Disclaimer — read this first

**Use DCX-neo at your own risk.** It changes live system settings, properties
and `device_config` flags. Most changes are reversible and **a reboot usually
fixes anything that misbehaves**, but a few are device-dependent — see the
warnings on [Gaming](#gaming) and the [Troubleshooting](#troubleshooting)
table. Before applying a lot of changes, make a [Backup](#backup--restore).
DCX-neo is a community tool, not affiliated with Google or any manufacturer.

---

## Table of contents

- [Requirements](#requirements) · [Setup](#setup) · [First run](#first-run)
- [Menu reference](#menu-reference): [Main](#main-menu) · [Gaming](#gaming) · [Battery](#battery) · [Optimize](#optimize-android) · [Auto](#auto-setup) · [CheckSetting](#checksetting-diagnostics) · [Tweaks](#tweaks) · [Backup & Restore](#backup--restore) · [Benchmark](#benchmark) · [App Manager](#app-manager) · [Wireless ADB](#wireless-adb) · [Settings Tools](#settings-tools) · [Shell & Tools](#shell--tools)
- [What actually works](#what-actually-works-vs-placebo) · [Persistence & root](#persistence--root) · [Troubleshooting](#troubleshooting) · [Credits](#credits)

---

## Requirements

| Requirement | Notes |
|---|---|
| **Windows PC** | Runs in `cmd.exe`. Windows 10/11 recommended. |
| **ADB** | On your `PATH`, **or** as `adb.exe` in an `adb\` folder next to `DCX-neo.bat` — DCX-neo adds that folder to `PATH` itself, so it works even on images that disable current-directory executable lookup. |
| **Android device** | **USB debugging** enabled and the PC authorised. |
| **USB cable** | Or Wi-Fi — the built-in **Wireless ADB** menu (option 13) handles pairing/connecting. |
| **PowerShell** | Built into Windows. Bootloader info uses it to stop a stalled `fastboot`, and Logcat capture to record in the background. |

---

## Setup

1. **Install ADB** — download **Android SDK Platform Tools** from Google, then
   add it to your `PATH`, or drop `adb.exe` (and its DLLs) into an `adb\`
   folder next to `DCX-neo.bat` (the Release already contains one; DCX-neo `cd`s into it automatically).
2. **Enable USB debugging** — Settings → About phone → tap **Build number**
   ×7 → Developer options → **USB debugging**. Connect and tap **Allow** on the RSA prompt.
3. **Run** `DCX-neo.bat` (double-click or from `cmd`).

---

## First run

On startup DCX-neo sets up ANSI colours, verifies ADB, and waits up to 10 s for
an authorised device. If more than one is attached it asks which to target; if
none appears you can jump straight to **[W] Wireless ADB setup** or **[R]etry**
instead of exiting. It then prints your device model and Android API level, e.g.
`Device: Pixel 7   API level: 34`, runs the leftover check below once per phone
boot, and opens the main menu. The Main, Gaming,
Battery and Optimize screens show a live header with **uptime** and **CPU load**.
The model is shown exactly as the phone reports it (`!`, `%` and a leading `;`
included); an API level that is not a number counts as unknown (`0`).

**Leftover check.** Once per phone boot, right after the device line, DCX-neo runs the read of **Shell & Tools → 7 Fix a broken feature** and lists up to three of its findings, most serious first: Play services, its framework or the Play Store disabled, a pinned thermal status, silenced logs, custom battery saver or background limits, *Don't keep activities*, animations at 0, a resolution override of another shape than the panel (it boxes the picture in or cuts it off), install checks off (Android 10 and older), DeviceConfig sync frozen. A display-size (density) override and a resolution override of the panel's own shape are left to the fix list: Android's own *Display size* setting writes the one, a maker's resolution switch (Samsung's *Screen resolution*) or the presets of Gaming → 9 the other. With one finding, **F** opens its fix and **H** hides it for this phone. With two or three the lines are numbered: **F2** opens the fix for line 2, **H2** hides line 2 for this phone (by that finding's key, so another state of Card 1 still shows) and goes on to the main menu, and **F** alone opens the fix list. **Enter** goes on to the main menu. A fix opened here uses the read just made, and its **Back** leads to the main menu. Nothing is written to the phone. Hidden findings are kept in `%USERPROFILE%\dcx_profiles\health\hidden_<serial>.txt`; the fix list still shows them, and its **U** brings them back. The boot checked last is kept beside it as `<serial>.boot`, so each phone is checked once per boot, by whichever DCX-neo window connects to it first. A phone without a usable serial or boot id, one still starting up, or one that does not answer is not checked, and the next connect tries again. The check shows on this screen, not under the main menu, which has no line to spare in Windows Terminal's 30-row tab. Each connect asks the phone for its serial and boot id (two quick calls), and the first connect of a boot reads it once more (a few seconds). Set `DCX_NOHEALTH` to any value before starting DCX-neo to skip the check and those calls.

While the splash screen, the main menu or one of the menus it opens waits for
input, the DCX logo glitches sideways now and then: a slice of it slides a few
columns and snaps back. Those menus are Gaming, Battery, Optimize Android, Auto,
the CheckSetting report menu, Tweaks, Shell & Tools, Wireless ADB, App Mgr and
Settings Tools. Questions and action screens stay still. One low-priority
PowerShell per window draws it only in the screen cells around the logo, so the
prompt, the cursor and what you type are never touched. It holds still after
three minutes on one screen and ends five minutes after the last prompt. It
stays off on a PC with one logical processor and in a remote desktop session.
It starts while the window is on code page 437: a PowerShell started under UTF-8
switches a classic console to a raster font that shows the box lines as `?`. So
if you answer the very first prompt within about two seconds, DCX-neo waits
until the animation is ready before the next screen.
If DCX-neo ends any other way (Ctrl+C), a double-clicked window still closes
within a few seconds. In a prompt you keep open, the logo stops once *Terminate
batch job (Y/N)?* is answered, and the hidden PowerShell ends within five
minutes; a later start removes the small `%TEMP%\dcx_anim_*` folder it leaves
once that is dated before today. To turn it off - with a screen reader, for one - set
`DCX_NOANIM` to any value before starting DCX-neo.

> Earlier builds got as far as the device line and then **closed instead of
> opening the menu** — see [Troubleshooting](#troubleshooting) if you're on an older copy.

---

## Menu reference

Wherever DCX-neo asks for a package name, part of one works too (`chrome`): it lists the matching apps to pick by number.

### Main menu

| # | Option | What it does |
|---|---|---|
| 1 | **Gaming** | GMS (full or safe subset), GPU renderer, ANGLE, display scaler, TCP/DNS, Game Mode, game performance monitor… |
| 2 | **Battery** | Two pages of battery / background toggles + diagnostics. |
| 3 | **Optimize Android** | One-shot maintenance (dexopt, fstrim, cache, compile…). |
| 4 | **Auto** | Applies a batch of safe optimisations in one go. |
| 5 | **CheckSetting** | Full device diagnostic report. |
| 6 | **Tweaks** | Status bar, quick-settings tiles, volume cap, font scale, night modes, DeviceConfig sync and more — the SystemUI-Tuner-style toggles. |
| 7 | **Reboot** | Reboots the device — asks for confirmation first. |
| 8 | **Exit** | Closes DCX-neo and removes this window's scratch folder, `%TEMP%\dcx_<number>`. The adb server is left running: Android Studio, scrcpy and other terminals share it, and killing it would drop their sessions and every Wi-Fi connection. |
| 9 | **Shell & Tools** | Interactive `adb shell`, a command library, logcat capture, bootloader info, sideloading an update, a check for broken apps, and a fix list for features a tweak or a debloat broke. |
| 10 | **Benchmark** | Quick CPU + storage micro-benchmark. The write is flushed to storage and the read bypasses the cache, so the storage numbers are storage, not RAM. |
| 11 / 12 | **Backup / Restore** | Save / re-apply toggleable settings. |
| 13 | **Wireless ADB** | One screen for every phone on USB and on this Wi-Fi, paired and new ones told apart as it looks: a phone's number uses, connects or pairs it; **Q** pairs one by QR code. Also `adb tcpip` over the cable, disconnect, back to USB. |
| 14 | **App Mgr** | Background restriction + debloat (remove/restore apps). |
| 15 | **Settings Tools** | Explorer, snapshot & diff, profiles, watch a key — these work on *any* settings key, not just the curated ones. |

---

### Gaming

| # | Option | What it does |
|---|---|---|
| 1 | **Toggle GMS** | Full disable/enable of Google Mobile Services (warns + confirms — disabling breaks push, Maps, sign-in, Pay…). Does **not** change Do Not Disturb / `zen_mode`. Also offers a **safe subset**: disable ads/telemetry-adjacent packages only (`adservices`, mainline telemetry and adservices, federatedcompute, partnersetup, feedback) while keeping Play Services running. Device Health Services (`apps.turbo`, battery estimates) and Private Compute Services (`as.oss`, Live Caption and Now Playing updates) are no longer in it. Off leaves a package that was disabled already and keeps a record per phone in `dcx_profiles` of what it disabled; On re-enables only those (with no record, from an older DCX-neo, each subset package that is disabled). |
| 2 | **Thermal override (temporary)** | `cmd thermalservice override-status` (0–6). This does **not** relax throttling: the framework *reports* the status you pick instead of the real one, so even `0 = NONE` is a lock, not "throttling off". Option **7** or a reboot clears the override and hands the reporting back to the device. Validated input. |
| 3 | **Toggle Package Verifier** | Writes `package_verifier_enable` (the screen says what that does): Android 10 and older check it before an install; from Android 11 Android itself no longer reads it, and whether Play Protect does is closed source. For adb installs, the command library's `verifier_verify_adb_installs` rows are the switch Android reads. |
| 4 | **Game Mode (FPS cap / render scale)** | One game gets its own FPS cap and render scale; the rest of the phone keeps its resolution and DPI. **Set**, **Show** and **Reset** per game (games only on Android 13+). Android 14+ uses `cmd game set` (custom Game Mode, kept across reboots), 13 a `game_overlay` entry plus Performance mode, 12 `cmd game downscale` (render scale only). Every write is read back. Replaces *Toggle Game-Overlay*. [Details](#game-mode). |
| 5 | **Performance props (debug/OEM dump)** | Large dump of debug/OEM `setprop`s — volatile and mixed; not a guaranteed FPS mode. Not all of it is volatile: besides `low_power` off, **On** writes eight persistent keys, `activity_manager_constants`, two OEM CPU keys and five `device_config` flags. It also **pins the thermal status at NONE** — only **Off** runs `thermalservice reset`. **On** first records the nine persistent keys it writes in the session undo file, so On then Off then Undo puts back the values from before On. **Off** records every key it deletes the same way, reads its six `device_config` deletes back, and warns that Android 14+ without root can accept a `device_config` delete and keep the value. **On** warns when the phone stopped answering. It no longer writes a 5-minute Doze delay (`inactive_to`), which made Doze start sooner, not later. SQLite durability is no longer switched off and the two vsync-disabling props are gone — [neither trade is worth making](#what-actually-works-vs-placebo). |
| 6 | **TCP / DNS / network mode** | TCP receive-window hint, **Private DNS** (Cloudflare / Google / AdGuard / Quad9 / your own DoT hostname / back to automatic), preferred network mode (LTE/5G), full revert. ⚠️ see below. |
| 7 | **GPU Renderer** | Switch the per-app HWUI renderer: `skiagl` (default) / `skiavk` (Skia Vulkan) / clear. Each write is read back. SurfaceFlinger's own `debug.renderengine.backend` is no longer set: SurfaceFlinger reads it only when it starts, so without root it never took effect. **Clear** still empties both. |
| 8 | **Force ANGLE for All Apps** | Route all GLES apps through ANGLE. ⚠️ see below. |
| 9 | **Display Scaler** | Lower render resolution + matching DPI (`wm size` / `wm density`) for more GPU headroom and lower power. Safe presets are computed live from the panel's native resolution (85 / 75 / 67 / 50 %), and from the density in force there, so Android's own **Display size** (a density override, shown on the screen) keeps its UI size; plus custom and one-tap reset, which also resets that Display size. A custom width, height or density under half or over double the panel's own is shown as a percentage of it and needs a second yes (a typo guard, 4800 for 480, inside the absolute limits). A separate **UI size (DPI-only)** mode changes element size without touching the resolution — a stand-in for the **Smallest width** developer option that some OEMs (e.g. Huawei EMUI/HarmonyOS) disable. Its percentages follow the resolution you are actually on: with a resolution override active (say the 50 % preset), "100 % UI" keeps the same size on screen instead of doubling it. Reversible, no root, persists across reboot; **included in Backup/Restore** (override or `wm size`/`wm density` reset). |
| 10 | **Game performance monitor** | A game's real frame rate and frame pacing from SurfaceFlinger's own frame statistics, with a thermal row about every 5 s. Also works for SurfaceView games, where `gfxinfo` shows nothing. Android 10+. See [Game performance monitor](#game-performance-monitor). |
| 11 | **Back** | — |

> **⚠️ Two of these are device-dependent (from real-world testing):**
> - **TCP / DNS / network mode** applies only a harmless TCP receive-window hint
>   by default (plus optional DNS / preferred-network). Earlier versions also
>   wrote deprecated Wi-Fi keys (`wifi_sleep_policy`, `wifi_idle_ms`…) that
>   **killed Wi-Fi on Android 15** — only **Revert** recovered it, not a reboot.
>   Those are gone; Revert still clears any leftovers from an old run.
> - **Force ANGLE** can **crash most apps on launch** on non-Pixel GPUs (e.g.
>   MediaTek). It's opt-in (Y/N) and **persists across reboots**, so a reboot
>   won't fix a crash loop — return here and **Disable**/**Delete**.

**GPU Renderer**, **ANGLE** and the **Display Scaler** are the genuinely
effective graphics switches. Verify a renderer change with
`adb shell dumpsys gfxinfo <package> | findstr Pipeline`, and a resolution
change with `adb shell wm size` / `adb shell wm density`. To see whether a change actually helped, play the same stretch of the game before and after it with **Game performance monitor** (option 10) and compare the two history lines.

#### Game Mode

Gaming → **4** gives one game its own frame-rate cap and render scale. A 60 fps cap on a 120 Hz phone is the most reliable no-root way to cut heat and stutter in long sessions, and a lower render scale gives the GPU fewer pixels to draw. The rest of the phone keeps its resolution and DPI (the **Display Scaler** changes the whole screen).

- **Games only (13+).** Android applies Game Mode only to apps that declare `android:appCategory="game"`. DCX-neo checks this first (`cmd game list-modes` on 14+, `dumpsys game` on 13) and changes nothing for any other app. Android 12's render scale works for any app.
- **FPS cap** (13+): 30, 40, 45, 60, 90, 120 or none. SurfaceFlinger holds a cap by skipping whole refreshes, so it works only while the screen runs at 2×, 3× … of it: 60 or 40 at 120 Hz, not 45. DCX-neo lists only the caps that fit one of the panel's refresh rates (from `dumpsys display`), or all six if that read fails. The cap applies at once.
- **Render scale:** 100 / 90 / 80 / 70 / 60 / 50 %. It applies the next time the game starts, so DCX-neo offers to close the game (Y/N; unsaved progress is lost) once Android has confirmed the change. On Android 12 the change itself closes a running game, so DCX-neo asks before it sends the new scale, and before **Reset** too.

| Android | What DCX-neo runs | How it is read back |
|---|---|---|
| 14+ (API 34+) | `cmd game set --downscale <s> [--fps <n>] <pkg>`, which selects custom Game Mode. "No cap" leaves `--fps` out: Android 14 rejects `disable`, and before its QPR1 update `0` as well | `cmd game list-modes` must say `current mode: custom`, and `cmd game list-configs` must show the scale and cap in the custom (mode 4) entry |
| 13 | `device_config put game_overlay <pkg> mode=2,downscaleFactor=<s>,fps=<n>,dcx=1`, then `cmd game mode 2 <pkg>` | the entry is read back, and `cmd game list` must show both values under mode 2 |
| 12 | `cmd game downscale <s> <pkg>` (no FPS cap before 13) | `dumpsys platform_compat` must list the game's `DOWNSCALED` and `DOWNSCALE_<n>` overrides |

What it cannot promise:
- **Not proven on screen.** A green result means "set and reported by Android". OEM game tools may override it; watch the frame rate to be sure.
- **Android 13:** a game can opt out (`allowGameDownscaling` / `allowGameFpsOverride = false`). The first 13 release (fixed in QPR1) also drops the FPS cap of any app that carries manifest meta-data. The read-back catches both and says so. On 14+ Android applies a shell override even to a game that opted out. DCX-neo's entry replaces any entry Google shipped for that game. Google Play services may put its own back at the next sync (**Tweaks → DeviceConfig server sync** can freeze that). 13's own `cmd game set` is not used: it refuses unless the game already has a Performance mode, and it forgets everything at reboot.
- **Reset** goes back to Standard: `cmd game reset` + `cmd game mode standard` on 14+, read back as `current mode: standard`; `cmd game mode 1` + `cmd game reset` on 13; `cmd game downscale disable` on 12, read back in `dumpsys platform_compat`. On 12–13 it deletes a `game_overlay` entry only if DCX-neo wrote it (the `dcx=1` tag, or the `mode=1` the old Low/Medium options left), and reads it back as `null`. An entry Google shipped is left alone.
- Game Mode is not in Backup or in the session undo file. **Reset** is its undo.

#### Game performance monitor

Gaming → **10**. Open the game on the phone, keep the screen on and pick **1**. Press Enter to measure the app in the foreground, or type a package. Then press **Y** and play normally. **Q** stops the run and shows the report. **R** clears a thermal status override mid-run.

**While it runs**, one row about every 5 s:

| Column | What it is |
|---|---|
| status | `Thermal Status` from `dumpsys thermalservice`: NONE, LIGHT, MODERATE, SEVERE, CRITICAL, EMERGENCY. A `*` means `IsStatusOverride: true`: the status is pinned, so the row shows the pin, not the phone's real throttling. Gaming → **Thermal override** and **Performance props On** pin it. Thermal override option 7, **Performance props Off**, this screen's option 2 or **R**, or a reboot clear it. |
| CPU / GPU / skin | Hottest sensor of each kind in the thermal HAL's current temperatures, in °C. If the HAL reports none, the hottest of the kernel's thermal zones (`/sys/class/thermal`), sorted by their names. `-` = the phone reports none. |
| batt | Battery temperature from `dumpsys battery`. |
| cool c/g/on | Highest CPU and GPU cooling (throttle) level, and how many cooling devices are above level 0. |
| headroom | Android 15+: `cmd thermalservice headroom 10`, the forecast 10 s ahead. 100 % is the SEVERE throttling threshold. |

**The report** comes from `dumpsys SurfaceFlinger --timestats -dump`. DCX-neo takes the game's busiest layer, matched by the app's uid on Android 12+ and by `<package>/` in the layer name on 10/11. It adds up all of that layer's entries, one per refresh rate and game mode, and shows:
- Average frame rate: 1000 / the mean time between two frames reaching the screen, over the whole run. This is SurfaceFlinger's own formula. It counts frame times in whole ms, so a steady 60 fps shows about 62 and a steady 120 about 125.
- Frames of 18 ms or more and of 35 ms or more: the share slower than a 60 fps or a 30 fps frame. These are TimeStats' own histogram buckets.
- Dropped frames, and on Android 12+ janky frames (FrameTimeline's own verdict).
- The refresh rate(s) in SurfaceFlinger's 30 Hz steps (a 144 Hz panel shows as 150), the game mode, and how much of the run the layer's frames cover.
- Peak temperatures, the worst thermal status and when throttling was first reported. The status shows as "not known" if the phone never reported one that was not pinned.

Each run adds one line to `%USERPROFILE%\dcx_perf\<serial>_<package>.txt`: date, fps, 18 ms+ and 35 ms+ shares, refresh rate, worst status, peak CPU/skin temperature and run length. The report lists the last five runs.

**What it changes on the phone.** Only SurfaceFlinger's frame-statistics collector.
- On many Android 11+ phones the collector already runs for Android's usage statistics. Starting a run resets it, so the phone loses the frame counts it has not reported yet. DCX-neo asks before doing that and leaves the collector running afterwards.
- If the collector was off, DCX-neo turns it on for the run, turns it off again and reads that back.
- If the statistics hold data but did not move during the check, the phone's screen was probably off. DCX-neo says so: turn the screen on and start again, so that DCX-neo never turns off statistics the phone itself is collecting.
- Before turning the collector on, DCX-neo sets a `debug.dcx.perfmon` marker and reads it back. If the marker cannot be set, the run does not start. The marker names the DCX window that set it. If that window comes back to this screen after a cut-off run, it turns the collector off and clears the marker; any other window (also the next one after you closed DCX-neo mid-run) asks first, since a run may be going on there. A reboot clears both.

**Limits.**
- Menus, loading screens and pauses count as slow frames, so measure during play.
- An app that hardly draws gives no meaningful frame rate. With fewer than 60 frames, or frames over less than a fifth of the run, the report says so instead of showing a green number. Apps like Discord draw only when something changes.
- If the phone's thermal HAL is not ready (`HAL Ready: false`), CPU, GPU and skin come from the kernel's thermal zones instead. A zone counts by its name: `cpu`, `gpu` or `g3d`, and `skin`, `shell`, `xo-therm` or `quiet` for the skin. A zone above 150 °C is a broken sensor and is skipped. Without such zones only the battery temperature can be shown. The screen says which, once.
- Android 10 records only packages starting with `com.` or `co.`.
- The phone's own statistics upload can reset the counters mid-run. The report warns when it can tell; "Frames cover" shows how much of the run was measured.
- Sensors the phone does not report are shown as `-`.
- If the phone stops answering, or turning the statistics off fails when the run stops, DCX-neo waits for a key before the report clears the screen, and a report with no frames names the lost phone first.

---

### Battery

Two pages.

**Page 1**

| # | Option | What it does |
|---|---|---|
| 1 | **Toggle Power Saver** | `low_power` / `low_power_sticky` — real battery saver. |
| 2 | **Toggle Animation** | Animation scales + related accessibility/blur flags. Off also pins long-press timeouts (see Tweaks). |
| 3 | **Wi-Fi/BT scan and related** | `wifi_scan_always_enabled`, `ble_scan_always_enabled` (the key Android reads for "Bluetooth scanning"; earlier versions wrote `bluetooth_scan_always_enabled`, a non-AOSP key that did nothing), scoring/netstats — not an OEM “auto Wi-Fi” switch. |
| 4 | **Toggle Sync (placebo key)** | Writes `master_sync_status` only — placebo on modern Android; kept for Backup round-trip. |
| 5 | **Samsung motion (OEM)** | OneUI motion-gesture keys. Placebo on non-Samsung devices. |
| 6 | **ZRAM preference (reboot)** | `zram_enabled` StorageManager preference; needs reboot; may no-op if the OEM has no zram toggle. |
| 7 | **Aggressive saver constants** | Not OEM “Extreme power saving” — tweaks `battery_saver_constants`, power mode, related flags. **On** and **Off** both record the three lists (`battery_saver_constants`, `battery_tip_constants`, `activity_manager_constants`) and the two `device_config` flags in the session undo file before changing them. |
| 8 | **Toggle Send Error** | Crash/diagnostic reporting keys (`send_action_app_error` + OEM extras). |
| 9 | **ART lock profiling (dev)** | `device_config … disable_lock_profiling` — developer/debug only, not battery/FPS. |
| 10 | **Toggle Logs/etc** | Broad log/metric silencing. **On** is a real revert: it reverts everything **Off** sets, including `persist.*` props that survive reboot. It also runs `cmd dropbox restore-defaults` and deletes the device_config flags it changed instead of writing a guessed value back. Does **not** freeze DeviceConfig server sync (that lives under Tweaks), no longer switches off SQLite durability ([why](#what-actually-works-vs-placebo)), and no longer deletes your `gpu_debug_layers` value. |
| 11 | **Next Page** | — |
| 12 | **Back** | — |

**Page 2:**

| # | Option | What it does |
|---|---|---|
| 1 | **Toggle Log (For User Apps)** | `cmd package log-visibility` for each third-party app, Android 11+ (refused below, nothing sent). This is app-visibility debug logging, off by default: **On** turns it on, **Off** puts the stock state back. |
| 2 | **Universal Toggle Logs/etc** | **Off** sets each `log.tag*` property the phone has to `S`, except `persist.log.tag`, `log.tag` and `persist.log.tag.snet_event_log` (Developer options' logger switch and the security log) and read-only `ro.*`, and records each old value per phone in `dcx_profiles\logtags_off_<serial>.txt` first; a value that cannot be recorded is not changed. **On** puts the recorded values back (after an older DCX-neo's Off, with no record: it empties the ones at `S`). |
| 3 | **Toggle Deviceidle Whitelist** | Bulk-remove apps from the Doze whitelist, or reset it. There is no add-one / remove-one entry here; system-app removal is guarded with a protected list. A line from the phone that is not a plain package name (letters, digits, `.` and `_`) is left alone, and the count is shown. Each removal counts only when the phone took it, and *Revert* reports after it ran. |
| 4 | **Hibernate App** | Hibernate a specific package. **Android 14+ (API 34+) only** — earlier APIs are refused in-menu. It records the app's background app-ops and battery-optimisation exemption in the session undo file first, and changes nothing if the phone does not answer that read. It asks before clearing the app's shortcuts, pinned ones included. **Stock** puts the six app-ops back to their defaults rather than resetting every app-op. It also sets the restriction level back to `adaptive_bucket` (Android's own default, not `unrestricted`), turns restart backoff back on, and says when the hibernation state could not be read. |
| 5 | **Refresh Rate Lock** | Lock 60/90/120 Hz, adaptive (1–120), or restore. Android 10 reads only the peak, so 90/120 there is a cap, not a lock (the screen says so); Android 9 and older read neither key, so nothing is sent. |
| 6 | **Force Doze Now** | Force deep idle now; unforce; or show state. |
| 7 | **App Hibernation (system-wide)** | Enable/disable Android 12+ system-wide hibernation. |
| 8 | **Account Sync Toggle** | Writes `master_sync_status` only — **placebo on modern Android** (UI says so). Real Auto sync is not rootless-writable; kept for Backup/Restore round-trip. See [What works vs placebo](#what-actually-works-vs-placebo). |
| 9 | **Voice Hotword Toggle** | Writes `hotword_detection_enabled` only — **likely a placebo on a phone** (UI says so): Android defines it for Wear OS watches, and nothing in a phone's Android reads it. *Hey Google* on a phone is switched in the Google app (Hey Google & Voice Match). Kept for Backup/Restore round-trip. |
| A | **Drain leaderboard + Wake-Lock Audit** | Which apps used the battery in the background since the last charge, ranked, with one key to open an app in App check. The raw Wake-Lock Audit report is its **W** (below). Android 12+, read-only. |
| B | **Toggle Finish Activities** | toggles `always_finish_activities` via ADB (many Android builds report the value correctly but only fully honor it when enabled through Developer Options). |
| C | **Per-app battery restrict** | One screen for a package: show inactive / standby-bucket / hibernation, then Light / Medium / Heavy / Unrestrict. Lighter than **Hibernate App** (no appops flood). Hibernation (the readout, Heavy and Unrestrict's undo of it) needs Android 12+, as `cmd app_hibernation` does. Heavy records the app's battery-optimisation exemption in the session undo file before any change; if the phone does not answer that read, nothing is changed. Every Heavy step is counted, and the exemption line appears only when the app had one. The restriction-level step needs Android 14 and is skipped below it, saying so; Android 15 renamed its *hibernation* level to `force_stopped`, which DCX-neo sends there. Medium's *restricted* bucket needs Android 11, so older phones get *rare*, said on screen. |
| D | **App check** | One app, one screen: everything in Android's own settings that can hold its notifications back, each with a verdict — force-stopped or never opened, paused, disabled, notification permission (13+), hibernated (12+), battery mode, standby bucket and idle, restriction level (14+). Then Android's own Restricted / Optimized / Unrestricted modes and a way back to the default. See [App check](#app-check). |
| 0 | **Back** | — |

**Drain leaderboard** (Android 12+, read-only: it changes nothing on the phone) ranks up to 15 apps by the phone's own battery estimate, in mAh, since the phone last reset its battery stats. That is normally the last full charge.

| Column | Meaning | Read from |
|---|---|---|
| **Bg** | Use while the app was not in the foreground: background, foreground services and cached. The list is ranked by it. | `dumpsys batterystats --usage` (Android 14+; the phone syncs its counters first, a few seconds), or the same lines of `--charged` (Android 12-13) |
| **Fg** | Use while on screen, or while the system kept it in the foreground (a keyboard, for example) | same |
| **Wake** | Alarm wake-ups **since boot**, not since the charge | `dumpsys alarm` (Alarm Stats) |
| **Now** | Holds a partial wake lock right now. Disabled locks are not counted. | `dumpsys power` |
| **Bucket** | App standby bucket: active, working, frequent, rare, restrict(ed), never, exempt | `am get-standby-bucket --user 0` |
| **Doze** | On the Doze exemption list: `user` (allowed in Battery optimisation) or `system` | `cmd deviceidle whitelist` |

- Some phones do not split use into foreground and background: all Android 12 phones, and phones whose kernel does not track CPU time per process state. There the list is ranked by **Total**, and the screen says so.
- The app figures are the phone's power model, not a measurement. Above the list DCX-neo shows what the battery gauge measured since the reset (`actual drain` in the dump; when that is 0 or missing, the phone's computed total). When the apps' estimates alone add up to more than that by a quarter, the board says the power model over-counts: compare the apps with each other, not with the battery.
- While **Toggle Logs Off** (page 1) is in effect, the phone stops reading per-app CPU time (`track_cpu_active_cluster_time=false`), so the CPU part of every estimate is under-counted. The board warns about it. **Toggle Logs On** restores it from then on.
- `?` means that query did not answer. The screen names which one and suggests **R**. If the battery stats themselves cannot be read, the screen says why (adb exit code, Android version not read, or no scratch folder).
- Only apps of the main user are listed; work-profile apps are not. Apps that share a UID, such as Play services and its companions, are one row ("+N shared"). Those rows and Play services itself cannot be opened from here; **D** still shows their details. If the app names were not read, nothing can be opened until **R**.
- 100000 mAh or more, and more than 99999 wake-ups, show as `100k+`.
- Keys:
  - **1-15** (gold numbers) opens that app in App check and comes back here.
  - **D**<n> saves `dumpsys batterystats --charged <package>` to DCX-neo's scratch folder and opens it in Notepad. The file is removed when you leave the board with **0**, or when DCX-neo exits.
  - **R** reads the phone again. Coming back from App check or the raw report shows the board as it was read; press **R** to see a change you made.
  - **W** opens the raw report.
  - **0** goes back.
- Right after a full charge the list is empty or short, because the phone restarts the stats then.
- A line from the phone with any character other than letters, digits, spaces and `. _ : , -`, or with numbers not in the expected shape, is left out, and the count is shown.

**Wake-Lock Audit** (**W** on the leaderboard) collects the key battery dumps into one `%TEMP%` report: held wake locks (`dumpsys power`), top holders since charge (`batterystats`), Doze state (`deviceidle`), top wakeups (`alarm`) and CPU consumers (`cpuinfo`). It then opens the report in Notepad, pages it, or summarises it, with a guide for spotting the app draining your battery. The five dumps take about 5 s, with progress shown. **0**, **Q** or **4** go back to the leaderboard.

#### App check

Battery → page 2 → **D**. Type a package name. (App Manager's **Restrict** and **Allow** also end on this screen, to show the result.) One screen shows what in Android's own settings can hold that app's notifications back:

| Line | Read with | Android |
|---|---|---|
| Force-stopped / never opened, paused, disabled | the user-0 line of `dumpsys package` (`stopped=`, `notLaunched=`, `suspended=`, `enabled=`) | 9+ |
| Notification permission | `POST_NOTIFICATIONS: granted=` in the same dump | 13+ |
| Hibernated | `cmd app_hibernation get-state` | 12+ |
| Battery mode | `cmd appops get … RUN_ANY_IN_BACKGROUND` and `cmd deviceidle whitelist` | 9+ |
| Standby bucket, idle | `am get-standby-bucket`, `am get-inactive` | 9+ |
| Android's own restriction level | `cmd activity get-bg-restriction-level` | 14+ |

Each line is **BLOCKS** (nothing arrives until it is fixed), **DELAYS** (things arrive late), **OK** or **i**, and the screen ends with a total. Lines that could not be read are counted in that total, so a gap never reads as all clear.

| Key | Mode | `RUN_ANY_IN_BACKGROUND` | Doze allowlist |
|---|---|---|---|
| 1 | Restricted | `ignore` | off |
| 2 | Optimized, Android's default | `allow` | off |
| 3 | Unrestricted | `allow` | on |

This is the mapping Settings itself uses. The legacy `RUN_IN_BACKGROUND` is set to match, because apps built for Android 7 and older obey only that op. **Unrestricted** asks first and says who needs it: apps that fetch their own messages, alarms, VPNs, trackers. It also puts the app in the *exempted* standby bucket. Taking an app **off** the allowlist asks first too. Apps on the phone's built-in allowlist are left alone for all three keys, since Android exempts them and Settings greys them out. Before each change, both background app-ops and the allowlist entry go into the session undo file (Tweaks → **14**); if the phone does not answer that read, nothing is changed. Every write is read back, and the screen ends in **[OK]** or **[WARN]**. On Android 9–11 Settings shows these as *Background restriction* plus *Battery optimization*.

**[4] Back to Android's default** only touches what differs from the default:
- the app-op goes back to `allow`;
- hibernation is switched off;
- on 14+, the restriction level goes back to `adaptive_bucket` if a tool left it elsewhere;
- a rare-or-lower standby bucket, or the inactive flag, is lifted with `am set-inactive <pkg> false`. That is a nudge, not a pin: Android re-rates the app from its real use or its predicted bucket at the next idle check, within about three hours. Using the app, or **Unrestricted**, is the lasting fix.

The Doze allowlist stays as it is. The app-op change goes into the session undo file; hibernation, idle and the restriction level are not recorded.

**[5] Check again** reads everything once more. **[6] Clear the force-stop** appears only when the app is stopped, and Back is then **7** instead of **6**. On Android 15+ it runs `pm unstop` and nothing opens on the phone. Android 14 and older have no `pm unstop`, but opening the app once clears a force-stop, so after **Y** DCX-neo opens it once (`monkey … LAUNCHER`). Either way the stopped state is read back.

Limits:
- Android 9 or newer, user 0 only.
- A phone maker's own battery manager (MIUI, EMUI, One UI …) is invisible to it, and the screen says so.
- A uid-level app-op override is shown, not cleared.
- Nothing the phone prints is parsed by cmd. Answers go to files in this window's scratch folder and are only matched against fixed words.

---

### Optimize Android

| # | Option | What it does |
|---|---|---|
| 1 | **Run bg-dexopt-job** | Trigger the background dexopt job. |
| 2 | **Run Fstrim** | Trim the filesystem. Runs **silently** (no output on success is normal); a refusal or a dropped link is a counted failure. Shows free space before/after. On some devices it only completes while charging + idle. |
| 3 | **Run Kill-all** | Force-stop third-party apps. First it asks the phone what has to keep running and skips it: the foreground app, the keyboard, the launcher, accessibility services, the default dialer and SMS app (where this Android can say), and four always-protected packages. Then it lists every app as **Stop** or **Skip** with the reason, warns that a force-stopped app gets no notifications or alarms until you open it, and does nothing without **Y** (Ctrl+C = No). Each stop is counted. |
| 4 | **Run Compile App** | Compile a single package — pick a mode (`speed` / `speed-profile` / `verify` / `quicken` / `everything` / `everything-profile`) and name; both are validated and the package must be installed. |
| 5 | **Run Clear Cache** | Trim or wipe app caches (wipe needs root). |
| 6 | **SurfaceFlinger offsets (retired)** | The Hz profiles are gone — they could not take effect (below). **Remove** clears values an older DCX-neo set. |
| 7 | **Run Clear Last Used** | A cleanup: the debug app, heap watches, unfinished shared-file uploads and the exit history Android keeps per app (which **Show broken apps** reads). Clearing every app's last-used time is a separate choice on Android 13+, said plainly: it is a test hook, and at the next idle check (within about 3 hours) Android puts each app it does not exempt in the *never used* standby bucket, with no alarms or background jobs until it is opened again. Nothing gets faster. It no longer runs `blob_store clear-all-blobs`, which deleted every app's shared BlobStore data. |
| 8 | **Compile All Apps** | Recompile **every** app (modes below). |
| 9 | **Animation Speed** | Set all three animation scales (0 / 0.5 / 0.75 / 1.0 / custom). Custom input is validated to the documented 0–2 range (comma decimals like `1,5` accepted). |
| 0 | **Back** | — |

**Compile All Apps — modes:** `everything-profile` (**recommended** — heavy
but profile-aware), `everything` (heaviest standard), `speed` (hot methods
only), `speed-profile` (Android default), and **heaviest optimization** (full
all-method compile + layouts + dexopt; uses the most storage/time). Compiling
all apps can take **5–30+ min** and warms the device — keep it on a charger.

**SurfaceFlinger offsets — retired.** The 60/90/120/144 Hz profiles wrote
`debug.sf.*` phase offsets and durations and said *Done*, but without root they
could not take effect. SurfaceFlinger reads them only when it starts, shell
cannot restart it, and the reboot that does restart it clears every `debug.*`
property first. **Remove** still clears values an older DCX-neo set this boot,
reporting each one. To pin the refresh rate, use Battery → Refresh Rate Lock.

> **Dexopt/compile are version-aware** (no choice needed). On **API ≤ 33** DCX-neo
> uses the classic `pm compile` / `pm bg-dexopt-job` path. On **API ≥ 34**
> dexopt is ART Service, so it uses `pm compile -m <mode> -f -a` and drops
> removed flags like `--check-prof` / `--compile-layouts`. It prefers
> `pm art dexopt-packages -r bg-dexopt`, falling back to `pm bg-dexopt-job`
> where a build doesn't expose `pm art`.

---

### Auto Setup

Runs a curated batch in one pass: logging cleanup (WindowManager trace
channels, dropbox rate limits), dexopt, `fstrim`, `am kill-all`, the
phantom-process flag, `binder_calls_stats`, autofill logging off, `logcat -c`.
Fastest way to a sensible baseline. It no longer writes SurfaceFlinger phase
offsets (they could not take effect; see Optimize), so it no longer stops at
step one when the refresh rate cannot be read. Each step is checked: errors stay
in view, the screen ends with a passed / failed count, and the *Auto Setup Is
Complete* notification is posted only when nothing failed.

It **no longer pins the thermal status** at LIGHT: an override stops the phone
reporting real heat until something clears it, for a benefit nobody can point at
(the Thermal screen still offers overrides, and can clear them). It also no longer
sets `persist.log.tag '*:S'`: liblog reads only the first character as a level
letter and `*` is not one, so nothing was ever silenced. A bare `S` works but
hides crash logs too, so it is your call, not something to apply behind your back.

> Auto Setup deliberately does **not** enable ANGLE (earlier versions did on
> Android 12+, which crashed apps on some non-Pixel devices). ANGLE is opt-in
> only (Gaming → Force ANGLE), so Auto stays safe for every device.

---

### CheckSetting (diagnostics)

Generates a timestamped report at `%TEMP%\dcx_report_<timestamp>.txt` (never
overwritten, so you can compare before/after). It covers hardware (SoC, ABI,
model), software (version, patch, build), memory in MB, storage, live state
(uptime, CPU, battery level in %, temperature in °C, voltage in mV, status and
health by name), display, **current values of the tweaks DCX-neo can change**
(including `master_sync_status` labelled as placebo and DeviceConfig
`sync_disabled_for_tests`), network mode, the first 20 Doze whitelist entries
and the first 40 lines of `dumpsys meminfo --oom`. Unset properties are listed
as `(not set)` (and `(no answer)` when the phone did not answer), so a missing line always means "not covered". Generation is ~50
device queries (≈8 s) with step-by-step progress. The window can't take input
until it finishes.

Open the report in Notepad, paginate with `MORE`, show an inline summary
(available RAM in GB, battery level and temperature), or **Diff vs previous report**
(the lines only in the older and only in the newer run **of the same phone**). The
last report is remembered per phone, by its adb serial, in
`%TEMP%\dcx_last_report_path_<serial>.txt`. Over Wi-Fi the serial is usually
`ip:port`, and Android 11+ picks a new port when wireless debugging restarts. A
report taken before that restart is not offered for Diff. The diff is saved next
to the new report as `dcx_report_<timestamp>_diff.txt`. On the report menu,
**0** or **Q** also work as Back.

---

### Tweaks

SystemUI Tuner and SetEdit territory, with no root and no companion app — the
`adb shell` user already holds `WRITE_SECURE_SETTINGS`, which is exactly the
permission those apps ask you to grant them.

**Every write here is undo-protected**: the value is captured to
`%USERPROFILE%\dcx_backups\dcx_explorer_undo_<timestamp>.bat` before anything
changes, and all of these keys are also covered by [Backup](#backup--restore).
The undo file records the value from before your **first** change to that key
this session, so changing font scale 1.0 → 1.15 → 1.30 and then running the undo
puts back 1.0. There is one session undo file per phone: switching to another
phone or connection starts a new file, and the earlier one stays for its phone.
A key whose first read got no answer is captured again at its next write. The
same goes for an app's background app-ops and Doze allowlist entry, and for the
DeviceConfig sync mode. The dark-theme switch (`secure ui_night_mode`) is
captured too.
The Tweaks menu shows the session/last undo and last backup paths; **[14] Undo /
backups hub** opens them in Notepad, runs undo/restore (DCX-neo stays open), or opens the backups folder.

| # | Option | What it does |
|---|---|---|
| 1 | **Clock — show seconds** | `secure clock_seconds`. Applies live — SystemUI watches the key. Heavily skinned clocks (some OneUI) ignore it. |
| 2 | **Battery percent** | `system status_bar_show_battery_percent`. Live on AOSP-based status bars. |
| 3 | **Icon blacklist** | `secure icon_blacklist` — hide status bar icons (rotate, alarm, bluetooth, DND, VPN…). 15-slot picker plus free text; icons that answer to two names write both. Re-hiding an icon can't pile up duplicates. A list on the phone holding a `!`, `^`, `*`, `?`, `;`, `=`, a space or a double quote is shown but not rewritten, since it could not be written back intact; **Clear** still works. A list the phone did not answer for when the screen opened is not rewritten either; the screen reads it again. An empty list (`""`, every icon shown) is read as one, not as no answer. When the key is **not set**, SystemUI hides its own defaults (rotate and headset on AOSP; some makers differ), so the first Hide asks whether to keep those two hidden, **Show** offers to show them (an empty list), and showing the last hidden icon writes an empty list instead of deleting the key, which would hide the defaults again. **Clear** deletes the key: back to those defaults. |
| 4 | **Demo mode** | Freezes the status bar into a clean fixed state — full signal, no clutter, 12:00 — for screenshots. Purely cosmetic; ends on exit or reboot. |
| 5 | **QS tile editor** | `secure sysui_qs_tiles`. Add the tiles Android ships but doesn't show: `dream`, `font_scaling`, `qr_code_scanner`, `onehanded`, `reverse`, `hearing_devices`, `notes`, `reduce_brightness`… Add at the end or the front, remove, reset. Applies live. Existing OEM `custom(pkg/cls)` tiles are preserved (paren-aware split); typing a new `custom(...)` spec is still declined toward Shell. A list holding a `!` or a double quote is shown but not rewritten; **Reset** still works. A list that was not read, or could not be split into tiles, changes nothing: Remove says so instead of calling it the default list. |
| 6 | **Volume cap** | The **software** safe-media-volume cap. ⚠️ see below. |
| 7 | **Heads-up notifications** | `global heads_up_notifications_enabled` — pop-ups on/off for every app at once. Deleting the key is **not** a reset to how the phone shipped: SystemUI reads a missing key as *off*, while phones ship with the key written to 1. |
| 8 | **Font scale** | `system font_scale`, clamped 0.5–2.0 (outside that, layouts clip and dialogs lose buttons). Comma decimals accepted: `1,15` → `1.15`. |
| 9 | **Long-press timeout** | `secure long_press_timeout`. ⚠️ Battery → Animation → **Off** also pins this key to 250 and **On** deletes it — whichever you run last wins. |
| 10 | **Stay awake while charging** | `global stay_on_while_plugged_in`, a bitmask: AC=1, USB=2, wireless=4, dock=8 (add them; 0 = off). Deleting the key gives **AC only**, not off — PowerManagerService reads it with a default of `BATTERY_PLUGGED_AC`. Rough on an OLED panel over time. |
| 11 | **Night** | Two different features share the name: **dark theme** (`cmd uimode night`) and **night light**, the warm blue-light filter (`night_display_*`). Both live here, labelled apart. Dark theme's undo, and a profile holding `ui_night_mode` 0, 1 or 2, go through `cmd uimode night` too: Android applies a plain write of that key only after a reboot. When the key was not set before, or held a custom schedule, the undo is such a plain write, and the screen says it applies after a reboot. |
| 12 | **More device tweaks** | Camera gestures (double-tap power, twist to flip), charging sounds/vibration (Secure on Android 10+, where Android reads them; Global below), storage low-space warning, battery-saver auto-trigger, freeform windows (needs a reboot, which the screen offers after a Y/N), default install location. |
| 13 | **DeviceConfig server sync** | `device_config set_sync_disabled_for_tests` — freezes **remote DeviceConfig flag updates**, not Google/account sync. Modes: `none` (default), `until_reboot`, `persistent` (survives reboot; confirm). Previously a silent side effect of Battery → Logs Off. Some builds (EMUI 14 among them) implement the setter but **not** the readback; DCX-neo says so rather than displaying a mode it never read, and Backup skips the key instead of guessing. |
| 14 | **Undo / backups hub** | Open or run the session/last undo `.bat` (DCX-neo stays open), open the backups folder, or open the last Backup file. Paths are shown on the Tweaks menu itself. After a run on Android 14+ that held `device_config` lines it notes that the count is what the phone accepted: without root such a value can be accepted and not kept. |
| 15 | **Back** | — |

> **⚠️ Volume cap — what it is, and what it isn't.** It lifts the **software**
> cap and the *"raise above safe level?"* nag (the EU hearing-safety rule) by
> writing `global audio_safe_volume_state`. It does **not** raise the hardware
> amplifier ceiling — that lives in vendor gain tables (the engineering menu)
> and needs root. Android reads the key **once at boot** and re-writes it back
> to *active* after every boot on a capped device, so this is a **per-boot**
> switch: set it, reboot, and that session runs uncapped. To re-arm it after
> each reboot without walking the menus, arm a
> [Profile](#profiles) for re-apply after reboot. On Android 14+ a *sound dose* regime replaces the
> old cap entirely; the screen offers its live levers instead where the build has the sound-dose
> command (Android 14 QPR2 and newer; the screen says when yours does not).

> **Dark theme won't budge?** Some ROMs lock night mode, and the uimode service
> then refuses the change **silently**. DCX-neo prints the mode the device reports
> back rather than claiming success — if the readout doesn't move, that's the honest answer, not a bug.

---

### Backup & Restore

**Backup** reads the first-class Settings / `device_config` / props / Display
Scaler (`wm`) / DeviceConfig sync targets DCX-neo toggles, including every
[Tweaks](#tweaks) key. It makes **64 capture calls** (58 `settings`, 3 props,
1 `device_config`, 1 `wm`, 1 sync mode) and writes a **stand-alone restore `.bat`** to
`%USERPROFILE%\dcx_backups\dcx_backup_<timestamp>.bat`.

**Backup tells you what it got.** It prints which group it is on as it goes,
and when it finishes, how many values it captured and how many it had to skip:

```
Backup complete. 64 values captured.
```
```
Backup saved, but incomplete. Captured 41, skipped 21.
```

A key is skipped if the device didn't answer for it: a Wi-Fi ADB drop, or the
settings service still coming up after a reboot. A key whose value holds a double
quote is skipped too, since no `.bat` line can carry it. The file records which,
and why, on a `:: DCX_SKIP` line. Skipped keys are simply absent, so a restore
leaves them as they are and does not delete them.

**What Backup does *not* cover.** It is a curated list, not a snapshot of
everything DCX-neo writes. Of the persistent keys each feature touches, Backup
captures: Logs Off 1 of 87, Performance 1 of 11 (`low_power`), Wi-Fi/BT scanning
2 of the 9 it writes, and **none** of Aggressive saver (5 keys), Send Error
(10), Samsung motion (4) or Game Mode (per game; its **Reset** is the undo).
The session undo file written by Tweaks, Explorer, profiles, the DNS screens and
the saver screens covers what you actually changed in a session. Backup covers
the curated set. Use both.

**Backups are tied to the phone they came from.** Each file records the device
serial adb uses and the phone's own serial (`ro.serialno`), which is the same
over USB and Wi-Fi. Restore compares them with the phone connected now. The
same phone under its other connection is restored there. A different phone is
named and refused rather than given another phone's screen resolution, density
and delete lines. Files from older DCX-neo versions carry no serial. They still
restore, with a line saying the device could not be verified.

A serial is recorded only if it is made of letters, digits and `. : - _ [ ]`
(USB serials, `emulator-5554`, `ip:port` and the mDNS names Android 11+ wireless
debugging uses). Any other serial would be parsed as batch code when the `.bat`
file runs, so the file is written untagged and DCX-neo prints a `[WARN]`. The
same goes for the Tweaks undo file, where DCX-neo also waits for a key so the
next screen does not clear the warning. For such a file, or one written while
adb reported no serial, Restore says it does not record which phone it came
from. Only files from older DCX-neo versions are described as predating device
tagging.

**A value the file cannot carry is never written as if it could.** A setting
holding a double quote (a Material You theme blob, for instance) becomes a
comment naming the key, not a mangled command. A key the device did not answer
for becomes a comment too, not a `delete`: empty output means the read failed,
while Android prints the literal word `null` for a key that is not set.

**ADB path:** those `.bat` files live under `%USERPROFILE%\dcx_backups` — *not* next to DCX-neo’s local `adb\` folder. New backup/undo scripts:

- **Embed** the full `adb.exe` path DCX-neo was using, also write
  `%USERPROFILE%\dcx_backups\dcx_adb_path.txt`, and fall back to `PATH`.
- **Stop with an error** (and wait for a key) if adb still can’t be found —
  they no longer silently no-op.
- Accept **`/nopause`** when DCX-neo launches them from the menu so control returns
  to Tweaks / Restore without closing the shared console. Double-clicking a
  `.bat` still pauses with *Press any key to close this window*.
- Put helpers (`:dcx_do`, `:dcx_hold`, `:dcx_report`) **before** `:dcx_main` so
  restore lines stay in the main body and the hold always runs.

Re-run **Backup** (or any Tweaks write) once under this DCX-neo to refresh older
scripts that still call bare `adb`, use `1) Add …` help text inside an `if`
block, or append restores after `:dcx_hold`.

```bat
@echo off
setlocal
set "DCX_NOPAUSE="
if /i "%~1"=="/nopause" set "DCX_NOPAUSE=1"
set "ADB=C:\...\DCX-neo\adb\adb.exe"   :: embedded by DCX-neo
...
echo Using adb: "%ADB%"
goto :dcx_main
:dcx_do
"%ADB%" shell %* >nul 2>&1
...
:dcx_hold
if defined DCX_NOPAUSE exit /b 0
pause
...
:dcx_main
set "DCX_OK=0" & set "DCX_FAIL=0"
call :dcx_do "settings put global window_animation_scale '1.0'"
goto :dcx_report
:: -> [OK] Restored n settings, none failed.
::    or [WARN] n restored, m FAILED - listed above.
```

Captured values are quoted; any settings/`device_config` key unset at backup
time becomes a `delete` (properties still become a comment) — so a restore
returns you to the exact prior state and never pins a property to an empty string.
Values are also read with delayed expansion **off**, so a value containing `!`
is captured whole; older files could store `Hi!There!` as `Hi` and then restore
that shortened text over your setting (see [Troubleshooting](#troubleshooting)).

**Backup refuses to run without the device attached, on purpose.** With no
phone answering, every read would be skipped and the file would hold nothing to
restore, so DCX-neo checks the device is there first and writes none. A key the
phone does not answer for during a backup is skipped and counted, never recorded
as a delete; a key that holds an empty value is restored as empty. If every read
fails, the backup says the phone stopped answering and deletes the empty file, and
Restore refuses a file with no restore commands.

**And it only says `Backup complete.` once it has checked the file is really
there** with real content in it. Antivirus and Controlled Folder Access guard
folders like `%USERPROFILE%\dcx_backups`; if the writes are blocked, you get a
clear failure and how to fix it, not a backup you only *think* you have.
**Restore reports what actually happened.** If the cable is pulled, wireless ADB
drops or authorisation expires part-way through its run of ADB writes, the rest
silently do nothing. Newer backup files count every write and end with
`[OK] n restored` or `[WARN] n restored, m FAILED` naming the failures; DCX-neo
also re-checks the device is still connected afterwards, which covers older
backup files. Restoring twice is harmless.

Because it's a normal batch file you can run it directly without DCX-neo (double-click 
holds the window until you press a key), edit out lines you don't want, or share it to 
reproduce settings elsewhere. **Restore** lists backups (newest first, 17 a page with **M** for more; a renamed file holding `!`, `%` or `^` is listed and picked under its own name), shows which device the chosen file
came from, confirms, then applies it with `/nopause` so DCX-neo stays open. To open
the backups folder in Explorer, use **[14] Undo / backups hub**; Restore itself
only restores.

#### Preview — what would this restore actually change?

At the confirmation prompt, **[P]** re-reads every key the backup covers from
the phone as it is *now* and compares the two. It writes nothing to the device.

```
 In the backup : 64 restore commands
 On the phone  : 64 values readable right now
 Would change  : 3

Restoring would write these - the phone holds something else today:
   set "DCX_CMD=settings put system font_scale '1.0'"
   set "DCX_CMD=settings put secure sysui_qs_tiles 'wifi,custom(com.x/.y:2),bt'"
   set "DCX_CMD=settings put global heads_up_notifications_enabled '1'"
```

Nothing to change is a useful answer too — it means the backup and the phone
already agree and restoring is a no-op. It is given only when the phone
answered: with nothing read, the screen says the phone gave no values and makes
no claim about the restore. Long values, such as a quick-settings list of many
tiles, are compared whole. From there you can open the full
comparison (the lines only in the backup, and only on the phone) in Notepad or page it in the window, then go back to the
prompt and decide. The reading pass is ~64 adb round trips, about six seconds,
and the screen says so rather than sitting blank.

It refuses two cases rather than guessing. An **older DCX-neo** backup's commands
cannot be lined up, so it says so instead of reporting "no differences". Such files
still restore normally. A file with no `:dcx_main` section is reported as truncated
or not a DCX-neo backup.

---

### Benchmark

A quick, repeatable micro-benchmark: a timed CPU loop (lower is better), then a
32 MB sequential write and a 32 MB sequential read with `dd` (higher M/s is
better). The write ends with `conv=fsync`, so it is timed until the data is on
storage, and the read uses `iflag=direct`, so it comes from storage, not RAM. An
older `dd` without them gets the plain command, labelled as including the cache
(write) or as memory speed (read). Run it before and after optimising to compare.
Works on devices that lack `seq`.

---

### App Manager

App-level controls (background restriction + debloat), main menu **14**. Background restriction is reversible; Debloat says before each removal how the app can come back.

| # | Option | What it does |
|---|---|---|
| 1 | **Restrict app background** | Asks for a package, then sets Android's own **Restricted** mode the way Settings does: `RUN_ANY_IN_BACKGROUND` (and the legacy `RUN_IN_BACKGROUND`) → `ignore`. If the app is on the Doze allowlist, it asks before taking it off. Read back, recorded in the session undo file, then [App check](#app-check) opens. Earlier versions wrote `deny`, which Settings shows wrongly: greyed out on 9–11 ("App not allowed to run in background"), no mode on 12–15, Unrestricted on 16. |
| 2 | **Allow app background** | Both ops back to `allow`. The Doze allowlist is left as it is, so the app ends up Optimized or Unrestricted; the session undo file restores an allowlist entry that Restrict took off. Read back and undo-recorded, then App check. |
| 3 | **Debloat by package name** | Remove an app for the current user (`pm uninstall -k --user 0`). Before anything runs, the name must be a valid package name (a letter, then letters/digits/dots/underscores) and installed (a phone that does not answer is said so, not taken as "not installed"). DCX-neo then says whether it is a system app (`pm list packages -s`): one comes back through Restore or a factory reset, any other app is uninstalled and only its store brings it back, which the screen says in yellow before you confirm. Data kept. Only pm's own `Success` line counts as removed; a `Failure [...]` is shown and the screen ends in a warning. |
| 4 | **Suggested bloatware** | Auto-detects your brand and lists only **vetted, safe-to-remove** packages that are **actually installed** (cross-vendor Facebook, optional Google apps, plus Xiaomi / Transsion / Samsung / Huawei sets). The package list is read fresh for each group, for this user only (`--user 0`: Android 13+ otherwise merges a work profile or Second Space, and an app removed here would be listed again); if the phone does not answer, the screen says so instead of *None of this group's packages are installed*. An app that is not a system app is marked `*`: it is uninstalled, not hidden. |
| 5 | **List installed packages** | Dump this user's packages to Notepad: all of them, or third-party apps only (`-3`, which leaves out system apps and their updates, and so most preinstalled bloat). |
| 6 | **Restore a removed app** | Bring a debloated system app back (`cmd package install-existing --user 0`). Part of a name lists only apps removed for this user. Android 8+: Android 7.1 and older have no such command, so there only a factory reset brings it back, and the screen says so. |
| 7 | **Back** | — |

**How removal works (and why it's safe).** Debloat uses `pm uninstall -k --user 0`: 
the app is removed only for the current user and its data is **kept** (`-k`). 
A system app's APK stays in `/system`, so you can restore it via **option 6** 
(Android 8+) or a **factory reset**. OTA updates may also bring packages back. 
An app that is not part of the system image (one from a store, or some preloads) 
is uninstalled instead: only its store brings it back, and DCX-neo says so first.

> **⚠️ Debloat warnings**
> - Only remove apps you recognise — removing a critical package can cause a
>   **bootloop**. DCX-neo hard-blocks known offenders, including system UI, phone,
>   settings, the settings and telephony providers, the permission controller,
>   Huawei core services (`com.huawei.hwid`, push, FIDO/`hwasm`, OTA) and Xiaomi's
>   Find Device and Security. It also blocks **`com.hoffnung`**, which looks like
>   bloat on Transsion Tecno/Infinix/itel phones but bootloops them.
> - The **Suggested** lists only ever show packages that are both
>   community-vetted as safe *and* installed. Confirmation is **per list, not
>   per app**: one `Y` removes the whole group that was printed above the
>   prompt, so read the list before answering. An app marked `*` is not a system
>   app and is uninstalled. Sources are UAD-NG and community debloat guides.
> - If something breaks after a debloat, use **Restore** (option 6, Android 8+)
>   or reboot; a factory reset restores every removed system app.

---

### Wireless ADB

Run DCX-neo over Wi-Fi with no cable. Reachable from the main menu (**13**) or from the startup screen when no USB device is found (**[W]**).

It is one screen. Every phone DCX-neo can see gets a row — on the USB cable, or on this Wi-Fi with Wireless debugging on — read fresh from adb, with what its number does next:

```
         Phone                Status       Address                Number does
  * [1]  Pixel 8              connected    192.168.1.23:41235     use it   or D1 = disconnect
    [2]  Galaxy A54           USB          USB cable              use it   or T2 = cable to Wi-Fi
    [3]  Galaxy S23           paired       192.168.1.40:37811     connect
    [4]  R5CT10ABCDE          NEW + code   192.168.1.52:42751     pair: type 4 and the code
    [5]  9A251FFAZ00          NEW          192.168.1.61:43399     connect, else pair (guided)
```

| Status | Meaning | Its number |
|---|---|---|
| **connected** / **USB** | adb has it. `*` marks the phone DCX-neo sends its commands to. | **Use it**: back to the main menu with that phone. This replaces *Select target device*. |
| **paired** | Wireless debugging is on and this PC is trusted: adb's own pairing list (`%USERPROFILE%\.android\adb_known_hosts.pb`) holds the phone, or DCX-neo connected it before. | **Connect**, by the phone's network name as adb's own auto-connect does, so adb does not list it twice. If its pairing dialog is also open and the phone refuses, DCX-neo asks for the code at once. |
| **NEW + code** | Not paired; its *Pair device with pairing code* dialog is open. | **Pair**: type the 6-digit code when asked, or the row and the code together (`4 482913`). adb then connects it. |
| **NEW** | Not paired; the dialog is closed. | **Connect, else pair**: one connect first (a PC the phone already trusts over USB gets in without pairing). If refused, DCX-neo waits up to 60 s for the pairing dialog and asks for its code. |
| **pair again** | It refused this PC just now: it forgot it, or was reset. adb's pairing list never forgets a phone, so only a refusal shows this. | **Pair**, as above. |
| **on 5555** | An `adb tcpip` phone: Android 10 and older, or one put on Wi-Fi with **T**. | **Connect**, no pairing. |
| **offline** | A Wi-Fi connection adb lost. | Drops it and connects again. |
| **allow USB?** | USB debugging is not allowed yet. | Waits up to 30 s for **Allow** on the phone. |

The other keys on the same screen:

| Key | What it does |
|---|---|
| **Enter** | The default printed in the prompt: back to the menu with the phone in use, else connect the one paired phone, else pair the one phone whose dialog is open, else look again. A default that just failed is not offered again. |
| **P** | Pair a new phone: the code for the one open dialog, or wait up to 60 s for one to open (**Q** stops). Typing the 6-digit code alone does the same when one dialog is open. |
| **Q** | Pair with a QR code: see *Pairing with a QR code* below. |
| **R** | Look again. |
| **D** / **D2** | Disconnect every Wi-Fi connection / only row 2 (both its entries, when adb has it twice). USB is untouched. |
| **T** / **T2** | Cable to Wi-Fi, any Android version. It reads the phone's Wi-Fi IPv4 address from `ip route`, runs `adb -s <serial> tcpip 5555`, then after one yes connects `ip:5555` and makes that the phone in use. **U** or a reboot undoes it. |
| **U** / **U2** | Back to cable mode: `adb usb` for a phone on Wi-Fi through `adb tcpip`, judged by whether adb still lists it 6 s later. A phone on Android 11+ Wireless debugging is refused without asking adb, because `adb usb` cannot end that: **D** drops its connection, and the toggle on the phone turns Wireless debugging off. |
| **H** | Help. From there **L** shows adb's raw lists (`adb version`, `adb mdns check`, `adb devices -l`, `adb mdns services`, and whether adb's pairing list exists) for when the screen looks wrong. |
| **B** | Back. With the phone in use attached, straight to the menu; with another attached, the device picker, which asks only when there are two. With nothing attached: back to the startup screen if you came from there; from the main menu the first **B** warns and the second goes. |
| `ip[:port]` | Connect to that address; a bare IP means port 5555. The address of an open pairing dialog asks for its code instead, and `ip:port 482913` pairs there. |

**Quick access.** When the screen opens with nothing connected and exactly one paired phone waiting, DCX-neo connects it once by itself; not while adb lists a device DCX-neo cannot read, and never with `DCX_WADB_NOAUTO=1` set. Coming from the startup screen's **[W]**, it then starts DCX-neo with that phone after 3 s (**S** stays). Every connect, pair and **T** makes that phone the one in use, so **Enter** goes straight back.

**Pairing with a QR code (Q).** Android 11 and newer can also pair by scanning. **Q** draws a code; on the phone open *Developer options → Wireless debugging → Pair device with QR code*, scan it, and keep that screen open until DCX-neo says *Paired*. The phone then announces itself on the network, and DCX-neo listens two ways: adb's own search, and its own question, which it also sends straight to the phone's IP (typed with **I**, or remembered from an earlier pairing or connection in `dcx_profiles\wifi_ips.txt`). After pairing it connects the phone: adb's own connect first, else it asks the phone for its connect port, then looks for that port on the address it just paired with (up to 20 s, that address only; `DCX_QR_NOPORTS=1` turns the look off), and last asks for just the port. On the QR screen, **B** makes the code bigger or smaller (the bigger one needs a window about 46 rows tall, more than DCX-neo's own), **R** draws a new one, **I** asks for the phone's IP and checks that this PC can reach it, and **Q** stops.

> **QR pairing may not work with a VPN or in a virtual machine.** A VPN on this PC can cut it off from the home network: AmneziaVPN's KillSwitch, on by default, blocks every device on the Wi-Fi while the VPN is connected, and with the AWG protocol it can also send home-network traffic into the tunnel. A virtual machine's NAT keeps the phone's announcement out. Disconnect the VPN; in a VM, press **I** and type the phone's IP, or bridge the VM's network. The QR screen notes a VPN or a VM it detects, and its timeout screen says what each address answered.

> **Security note:** while Wireless debugging is on, any PC paired with the phone on the same network can run adb commands. Turn it off when done.

**Finding phones.** The rows come from adb's own network search (mDNS). A phone keeps its name, `adb-<serial>-<id>`, across reboots and port changes. DCX-neo remembers each name's model in `dcx_profiles\wifi_phones.txt` and lists up to three of them under the rows as *here before, not seen now*. Nothing listed? The phone must be awake on the same network, not a guest Wi-Fi. A firewall may block the search (UDP 5353). adb 35.0.2 to 36 (DCX-neo ships 35.0.2) only searches network adapters that were up when its server started (adb 37 follows network changes). Typing works then: the main screen's `ip:port` connects, and the pairing dialog's `ip:port` with its code (`192.168.1.5:37000 482913`) pairs. Rows without an IPv4 address, odd names and another program's QR-code pairing are left out; DCX-neo's own QR code is on **Q**. A connection under a name DCX-neo cannot read is counted under the list instead. At most thirty phones are read, so a flood of names cannot stall the screen. Android 17 can announce a phone twice, naming its connection `adb-<serial>-<id> (2)._adb-tls-connect._tcp`. DCX-neo's adb command lines cannot carry the space in that name, so the startup wait, the device picker and this screen also connect such a phone at its `ip:port` and use that.

> **More than one device attached?** adb refuses to act when it cannot tell which device
> you mean — every command fails with *more than one device/emulator*. So on startup DCX-neo
> enumerates the authorised devices and sets `ANDROID_SERIAL` to the one you choose. One device
> is selected silently. Two or more get a picker that labels each entry **USB** or **Wi-Fi** and
> shows its model. In Wireless ADB a phone's number does the same. There, **B** brings the picker
> back only when the phone in use is gone and two are attached. The header shows the transport.
>
> Only a serial made of letters, digits and `. _ : - [ ]` becomes the target (the brackets are for
> IPv6 addresses). The serial goes to adb and into backup files, where a space, a `!` or a shell
> character would change what runs. A device with any other serial is left out, and DCX-neo says
> how many. If it is the only one attached, adb still uses it; DCX-neo just does not pin it.
>
> This matters most for a case DCX-neo creates itself. **T** runs `adb tcpip 5555`
> and connects over Wi-Fi *while the cable is still attached*, so the same phone appears
> twice: once by USB serial, once as `ip:5555`. Either entry works; the picker just makes
> you say which. Pull the cable, or use **D** and the row, if you would rather have one.

The old standalone `wirelessadb.bat` is **removed** — this menu replaces it
(that script only did `adb connect`, with no Android 11+ pairing support).
`opencmd.bat` remains if you want to use ADB separately from DCX-neo. It opens a prompt
already in the bundled `adb` folder, with that folder **on PATH** and the server started,
then reports what is attached and in what state. The PATH part matters on hardened and
enterprise Windows images, which set `NoDefaultCurrentDirectoryInExePath` so cmd does not
search the current directory for executables. The PATH entry also keeps `adb` working after you `cd`
elsewhere. A `;` in the folder's name is fine too, and so is a `!`, even when delayed
expansion is on by default (the `DelayedExpansion` registry value that `cmd /?` describes)
or `opencmd.bat` is started from a batch file that has it on.

---

### Settings Tools

The generic half. These work on **any** key in the settings provider, including
every key DCX-neo has no menu row for — the [Tweaks](#tweaks) list is curated, this
one isn't. Reachable from the main menu (**15**).

| # | Option | What it does |
|---|---|---|
| 1 | **Settings explorer** | `list` / `get` / `put` / `delete` across `system`, `secure` and `global`. Every write echoes the exact command, asks to confirm, shows a read-back, and saves the old value to an undo script first. Keys and values are whitelist-validated — anything with spaces or shell metacharacters is declined toward **Shell** rather than mangled. A key the phone does not answer for is reported as no answer, not as `null` (an unset key), and nothing is written; **list** says so too rather than print an empty table. |
| 2 | **Snapshot & diff** | Dump all three tables to `%USERPROFILE%\dcx_snapshots\`, flip a toggle in the device's own UI, dump again, diff. This tells you **exactly which key that toggle writes** — the fastest way to find OEM-specific settings DCX-neo doesn't know about. If the phone gives no values, nothing is saved and the screen says so. |
| 3 | **Profiles** | Plain text in `%USERPROFILE%\dcx_profiles\`, one `namespace`\|`key`\|`value` (or `DELETE`) per line. **Check** a profile against the phone (writes nothing), **Apply** only the keys that differ (each read back), three **goal presets**, and **re-apply after reboot**. See [Profiles](#profiles). |
| 4 | **Watch a key** | Poll one known `namespace`/`key` once per second while you flip a toggle on the phone. Auto-stops when the value changes (or press **Q**). Faster than snapshot/diff when you already know which table to watch. An unanswered poll is reported, not taken as a change, and the watch goes on. A key holding an empty value (`""`, such as `enabled_accessibility_services` with no service on) is told from no answer, so a change to or from it is seen. |
| 5 | **Back** | — |

#### Profiles

| # | Option | What it does |
|---|---|---|
| 1 | **Save Tweaks-only profile** | The curated Tweaks keys, as the phone holds them now. A key that is not set is saved as `DELETE`. Saving under an existing name asks before replacing it; the old file is replaced only once the new one is complete, and a profile that is read-only or in use is reported, not "saved". A save with no values from the phone keeps no file and leaves an existing one as it was. |
| 2 | **Save full stack** | The same, plus the Battery/Gaming keys (animation, refresh, ANGLE, low_power, zram, scan-always, hotword…). |
| 3 | **Check a profile** | The pick lists profiles newest first, 23 a page with **M** for more. A profile is plain text, saved as ANSI or UTF-8; one saved as *Unicode* in Notepad is read too. Reads every key in the profile and compares it with the phone: `[+]` it matches, `[WARN] … differs: phone X, profile Y`, `[!]` no answer. Nothing is written. |
| 4 | **Apply a profile** | Writes only the keys that differ, then reads each one back. Ends in `[OK]`, or `[WARN] n passed, m failed`. A failed key shows what the phone reports and the adb exit code: 255 means the phone refused it, 1 means the connection dropped, and 0 with a wrong value means the phone accepted the write and ignored it. |
| 5 | **Goal presets** | Snappier, Longer battery, Easier to read (below). |
| 6 | **Re-apply after reboot** | Arm one profile for this phone. DCX-neo checks it after a reboot, when DCX-neo starts or you leave Wireless ADB. |
| 7 | **Open the profiles folder** | — |
| 8 | **Back** | — |

Lines starting with `#` are ignored. Every line is validated again on Check and Apply, because anyone can edit a profile file. A bad namespace, key or value prints `skip - …`, and the rest still runs. A line holding `%`, `!` or `^` is skipped, because cmd would read `%NAME%` or `!NAME!` in it as a variable on this PC, and a `^` as an escape. A namespace typed as `System` is sent as `system`. A profile DCX-neo cannot read, for example one another program has locked, shows `Could not read <name>`, and the list asks again. Check compares the text exactly, so `60` and `60.0` count as different, and Apply then writes the profile's text. Reading a value back proves it is stored, not that the phone uses it: a skin can ignore a key it doesn't read.

**Goal presets.** A preset reads its keys first and shows `now -> preset` for each one. It only moves a key toward the goal. A key that is already there is `kept`. A key that is empty, is not a plain number, or holds a value DCX-neo could not save for undo is `left alone`. Nothing is written until you press **Y**. Before writing, DCX-neo saves `before_<preset>_<time>.txt` in the profiles folder. It holds the old value of exactly the keys the preset changes, or `DELETE` for keys that were not set. **Apply that file to undo the preset.** The session undo script in `dcx_backups` also records the first value of every key DCX-neo changed in this session. DCX-neo builds the presets from its own rules each time rather than shipping them as files, because what they change depends on the phone.

| Preset | Key | Goal | Changed when the phone has |
|---|---|---|---|
| Snappier | `global` `window_animation_scale`, `transition_animation_scale`, `animator_duration_scale` | 0.5 | more than 0.5, or not set. 0 (animations off) is kept. For a scale that was not set, the `before_` file holds `1.0`, not `DELETE`: Android keeps the running scale when one of those keys is deleted, until the next reboot. The session undo file and Backup put an unset scale back as `1.0` for the same reason. |
| Longer battery | `global low_power_trigger_level` | 20 % | less, or not set. A higher trigger is kept. |
| | `system screen_off_timeout` | 30 s | longer. Not set means 15 s, so it is kept. |
| | `system screen_brightness_mode` | 1 (automatic) | anything else |
| | `system peak_refresh_rate` | 60 | more, `Infinity`, `0` (no cap), or not set. Android 10+ only, and only when the panel lists a mode above 60 Hz. |
| | `system min_refresh_rate` | 0 (no floor) | more than 60, or `Infinity`. Android caps the rate at the larger of min and peak, so a high min would cancel the 60 Hz cap. Not set means 0, so it is kept. Android 11+ only (10 does not read it), and only when the panel lists a mode above 60 Hz. |
| Easier to read | `system font_scale` | 1.3 | less, or not set |
| | `secure long_press_timeout` | 1000 ms | less, or not set |
| | `system status_bar_show_battery_percent` | 1 | anything else |
| | `system screen_off_timeout` | 2 min | shorter, or not set (Android then uses 15 s) |
| | `secure high_text_contrast_enabled` | 1 | anything else |

The 20 % battery-saver trigger only counts when battery saver is scheduled *Based on percentage*, and DCX-neo warns when the phone follows *your routine* instead. Battery saver never turns itself on while the phone is charging, and a USB cable charges it, so unplug to see it work. Font size 1.3 can clip text in some apps, and some skins ignore high-contrast text. Longer battery and Easier to read both set the screen timeout, and the one applied last wins. Each keeps its own `before_` file.

**Re-apply after reboot.** Some values don't survive a reboot. Android sets the volume cap back to active at every boot and reads that key only while booting, so re-applying it after a reboot keeps the *next* boot uncapped. **6 → Arm a profile** keeps a copy of that profile for this phone in `dcx_profiles\rearm\`. When DCX-neo starts, or you leave Wireless ADB, and the phone has rebooted since, DCX-neo checks the copy, lists the keys that drifted, and asks **Re-apply them now?** once per boot. A reboot sent from DCX-neo itself is checked at the next of those, not the moment the phone is back. Nothing is written without **Y**, and each key is read back. DCX-neo recognises the phone by its own serial (`ro.serialno`, the same over USB and Wi-Fi) and a reboot by the kernel's `boot_id`. A phone without a usable serial or boot id is not armed, and DCX-neo says so. If the phone is still starting up, or some keys can't be read, DCX-neo waits for the next check. If you edit the profile later, arm it again. **6 → Turn it off** removes the copy. With nothing armed, re-apply costs no extra adb calls when the phone connects (the leftover check makes its own, see [First run](#first-run)).

---

### Shell & Tools

Main menu **9**. The interactive shell is item 1 here.

| # | Option | What it does |
|---|---|---|
| 1 | **Interactive shell** | Plain `adb shell`. Type `exit` to come back. |
| 2 | **Command library** | 69 ready-made `adb shell` commands in eight groups (device, apps, battery, display, network, diagnostics, settings, installing apps), with search and favourites. |
| 3 | **Logcat capture** | The phone's crash log, or a recording of one app or everything while you reproduce a problem. |
| 4 | **Bootloader info** | Reboots a USB phone to its bootloader, reads what it reports (unlocked, secure boot, slot, versions) and boots it back. Read-only. |
| 5 | **Sideload an update** | Sends a full OTA package (`.zip`) to the phone's recovery with `adb sideload`. |
| 6 | **Show broken apps** | Lists apps that crash, apps built for another processor type or for an Android too old for this phone, and data left behind by apps that are gone. Removes the one you pick. |
| 7 | **Fix a broken feature** | Fourteen symptoms, from "push messages broken" to "feature flags stopped updating", each checked against the leftover that causes it, with a fix that records its undo first and is read back. [Details](#shell--tools) below. |
| 8 | **Back** | — |

**Command library.** Each command shows what it runs and the Android version it needs before anything happens. One that only reads runs at once. One that changes the phone (`[change]`) asks first and shows its undo. One that deletes data (`[deletes]`) asks in red, and refuses the phone's storage apps (package names with `.providers.`, which hold contacts, messages and settings). Where a command needs an app or a number, DCX-neo asks for it: the app through the package picker, the number as digits only. A command that needs a newer Android than the phone has says so first. A read runs anyway; a change or a delete is refused, as it is when the phone does not report its Android version, because an older Android can read the same words as another command (before Android 13, `pm clear --cache-only` ignores the option and deletes all of the app's data). A settings change shows the value it replaces. Output can be paged, opened in Notepad or saved to `%USERPROFILE%\dcx_logs`. **9** searches the notes and commands for a word. **F** on a command adds it to the favourites (**10**), kept in `dcx_profiles\library_favourites.txt`. The Android version each command needs was checked against the Android source code.

**Logcat capture.** Everything is saved in `%USERPROFILE%\dcx_logs`.
- **Crash log** reads the phone's own crash buffer (`logcat -b crash`, Android 5+): how many apps crashed and which, Java crashes and native ones (the `>>> package <<<` header Android writes for a native crash).
- **Record** starts from now, not from what the log already held, and **Q** stops it; the window title shows how long it has run. For one app, Android 12+ filters on the phone (`--uid`), Android 8–11 records the uid column and DCX-neo keeps that app's lines in a second `_app.txt` file, and older Android records everything and says so. When the whole log has lines but none from the app, the screen says that, not *Nothing was logged*.
- The recording runs as a hidden `adb` process whose PID DCX-neo keeps, so **Q** stops exactly that process, never one picked by window title. If the window is closed mid-recording, the next visit to this screen, in any DCX window, stops it; each window keeps its own PID file with the PID of its window, so a recording another open window is making is left alone. If the phone disconnects, the screen says the recording stopped by itself.

**Bootloader info.** USB only, and Windows needs a driver for the bootloader mode too: Google's USB Driver for a Pixel, the maker's driver for other phones. Without one, DCX-neo waits 60 s and says so, with how to start Android again. Every `fastboot` call has a 20 s limit, since `fastboot` can wait forever on a phone that stops answering. The values are shown as the bootloader sends them; one it does not answer is *not reported*. **S** saves the full `getvar all` list to `dcx_logs`.

**Sideload an update.** For a full OTA package made for this phone, such as the ones phone makers publish. Stock recovery checks the package's signature and refuses one for another phone or an older build; a custom recovery checks nothing, so there only a package for this exact build is safe. USB only.
- DCX-neo shows the file's SHA-256 to compare with the download page, and warns below 50 % battery.
- Android 10+ can go straight to sideload mode (`adb reboot sideload`); older phones go to recovery, where you pick *Apply update from ADB*.
- In sideload mode recovery answers success to adb whatever the install did, so `adb exit 0` only proves the transfer. DCX-neo reads the build before and after: **the build changed** is the real result. The *before* is read only while the phone runs Android: a custom recovery would answer with its own build. Packages over 16 GiB, or 2 GiB before Android 10, are refused.

**Show broken apps.** Read-only until you pick an app. One `dumpsys package` dump and one crash-history read give four kinds of finding:
- **Crashed, stopped responding or failed to start.** Android 11+ keeps the last 16 exits of every app (`dumpsys activity exit-info`). The screen counts the ones that were a crash, a native crash, an ANR or a failed start, with the newest time. A force stop or a kill by the system is not counted. Android 10 and older have only the crash log since the phone last started, so the screen says which history it read.
- **Built for another processor type.** An app whose native code is not in the phone's `ro.product.cpu.abilist` cannot be started by Android (it fails silently). On Android 14+ a 32-bit-only app on a 64-bit-capable phone is flagged too: it runs, but Android warns when it starts that it is not compatible, until that warning is dismissed once.
- **Built for an old Android.** An app whose target Android is below the phone's `ro.build.version.min_supported_target_sdk` gets Android's *built for an older version* warning when it starts, until that warning is dismissed once; it still runs.
- **Data left behind** by apps that no user on the phone has installed (listed by `pm list packages -u` only, or recorded without a package). An app that a work profile, Private Space, Secure Folder or a second user still has, or that Android 15+ archived (it keeps the data to restore the app), is listed apart and never offered.
System apps with a crash history are shown but never offered for removal - update them or clear their storage. A number removes a third-party app **with its data** (`pm uninstall --user 0`, no `-k`), or purges a leftover (`pm uninstall` for every user, after the phone confirms once more that no user has the app or keeps it archived). On a one-user phone the app is then gone for good and `install-existing` cannot bring it back, so kept data would only be the next leftover. Only `pm`'s own *Success* counts. The phone is then asked again and the list read fresh. A phone that does not hand over a list is said so, never read as *nothing found*. **S** saves the list to `dcx_logs`. The Android 11+ history and the package fields were checked against the Android source code.

**Fix a broken feature.** Fourteen symptoms, each tied to the leftover that causes it: a tweak, a debloat or another tool can leave a setting behind long after it was forgotten, and a reboot does not clear most of them. Opening the list reads the phone once - one `adb shell` call whose answers the phone's own shell reduces to fixed words, ending with a marker line. Without the marker the phone did not answer, and nothing is judged: it never reads as *nothing found*. Each row is **[POSSIBLE]** (the leftover is there), **[ok]**, **[?]** (that part did not answer), **[-]** (not on this phone or this Android) or **[i]** (the card does its own check). A card shows what it found, what its fix does and does not do, and the exact commands, and changes nothing without **Y**. Before each change the old state goes into the session undo file - the same `dcx_explorer_undo_<timestamp>.bat` Tweaks uses, so **Tweaks → 14** runs it - and after it the phone is asked again: `[+]` only when the phone confirms, and the screen ends in `[OK]` or `[WARN]`. A change whose old state could not be read is not made, and the screen says so. A card with a part the phone did not answer says *nothing to fix in what could be checked*, never plain *nothing to fix*.

| # | Symptom | What the card looks for | The fix (its undo is recorded first) | Android |
|---|---|---|---|---|
| 1 | Push messages or Google sign-in broken | Play services (`com.google.android.gms`) disabled or removed for this user, or Google Services Framework (`gsf`) disabled (the framework counts only where Play services is installed: without it, it carries no push); Play services' `RUN_ANY_IN_BACKGROUND`, `RUN_IN_BACKGROUND`, `WAKE_LOCK`, `START_FOREGROUND` or `INSTANT_APP_START_FOREGROUND` app-op at `ignore`; Play services set inactive (`am get-inactive`); its standby bucket rare, restricted or never | `pm enable --user 0`, `cmd package install-existing --user 0`, `cmd appops set … allow` (and a uid-level override is flagged if it still blocks), `am set-inactive … false`, `am set-standby-bucket … active`, each only for the part found. It undoes a deliberate de-Googling (Gaming → 1), and says so. The package, inactive and standby states are read again when the fix runs (`pm disable`, `pm disable-user`, or `pm disable-until-used`); anything no longer held back or without an answer is left alone. | removed / app-ops 8+, bucket 9+ |
| 2 | Play Store missing or will not open | `com.android.vending` disabled, or removed for this user | `pm enable --user 0`, or `cmd package install-existing --user 0` | removed: 8+ |
| 3 | A removed system app is missing | system apps removed for this user (`pm list packages -s -u` minus the installed ones); the first 15 by name are listed, App Mgr → 6 takes any by name | the one you pick: `cmd package install-existing --user 0`. Its undo removes it again and keeps its data (`pm uninstall -k --user 0`). | 8+ |
| 4 | Animations instant or missing | an animation scale at 0: screens change at once, and at an animator duration scale of 0 loading spinners and other app animations stand still too. Battery → 2, Optimize → 9 and Accessibility's *Remove animations* write 0. | `settings put global <scale> 1.0`; the card says to leave them if you switched animations off | all |
| 5 | Screen resolution or display size changed | a `wm size` or `wm density` override: everything looks bigger or smaller, and a size override of another shape than the panel boxes the picture in or cuts it off. Gaming → 9, the Display Scaler, sets both on purpose; Android's own *Display size* setting writes a density override, and a maker's resolution switch (Samsung's *Screen resolution*, for one) a size override of the panel's own shape. The card says to leave an override you chose. | `wm size reset`, `wm density reset`; the undo puts the override back | all |
| 6 | Phone hot, but apps do not back off | the thermal status pinned (`IsStatusOverride: true`; Gaming → 2 and Gaming → 5 *Performance props* On pin it): the phone reports the pinned status instead of its real one, so apps and games that ease off when it gets hot never hear that it does | `cmd thermalservice reset`, the safe direction - the phone's own throttling never stopped. The status is read again when the fix runs. If it is not pinned, nothing is changed. The undo pins the old status again. | 10+ |
| 7 | Battery saver acts oddly, or apps get killed | `battery_saver_constants` or `activity_manager_constants` set (Battery → 7 *Aggressive saver*, Gaming → 5 *Performance props*); `debug.force_low_ram` true when `ro.debuggable` is 1 (it does nothing on a user build and goes at a reboot) | `settings delete global …`, `setprop debug.force_low_ram ''` (clears the property to unset rather than writing `false`); once they are gone, Android's own defaults apply | all |
| 8 | Apps restart when you switch back to them | `always_finish_activities` 1 (*Don't keep activities*, from Developer options or Battery page 2 → B): Android closes every screen you leave, so an app starts over when you switch back and can lose what you typed | `settings put global always_finish_activities 0` | all |
| 9 | Crash logs or bug reports come out empty | `persist.log.tag` or `log.tag` starting with S, F, A, E or W (an older DCX's Logs Off wrote them, as can another tool). Android reads only that first letter, upper-cased (AOSP liblog): S or `false` silences every log, F and A keep only fatal-level lines, and E and W drop lower levels | `setprop <tag> ''` for the silencing tag(s) only; Battery → 10 **On** reverts the rest of Logs Off | all |
| 10 | Installs not checked | `package_verifier_enable` 0 (Gaming → 3): Android 10 and older then skip the check before an install | `settings put global package_verifier_enable 1` | 10 and older; 11+ does not read it |
| 11 | Location poor indoors | `wifi_scan_always_enabled` or `ble_scan_always_enabled` 0 (Battery → 3): location indoors leans on these scans, so with them off it is slower and less exact. Switching them off is also a privacy choice (Settings → Location → Location services), which the card says. | `settings put global <key> 1` | all |
| 12 | Doze holds back system apps | system apps taken off Doze's system list (Battery page 2 → 3), as `dumpsys deviceidle` lists them: Doze then holds them back like any other app, so their alarms, sync and push can come late | `cmd deviceidle sys-whitelist reset`, after one undo line per app (`sys-whitelist -<app>`). A listed name that is not a plain package name stops the card - its undo line could not be written - and the card says so and holds, never *nothing to fix*. The removed list is read again when the fix runs. No answer, or an empty list, means the reset does not run. | 8+ |
| 13 | One app's notifications are late | - | opens **App check** for the app you name; its Back returns to the list | 9+ |
| 14 | Feature flags stopped updating | DeviceConfig sync frozen, `persistent` or `until_reboot` (Tweaks → 13; older DCX froze it in Battery → Logs Off): the phone takes no feature-flag updates from the server. Not account sync. | `device_config set_sync_disabled_for_tests none` | 11+ |

A command the phone's Android does not have is not sent; when the phone does not say which Android it runs, a card that needs a newer one does not try either. On Android 7.1 and older a removed app cannot be put back (there only a factory reset brings it back), and cards 2 and 3 say so instead of *nothing to fix*. **R** reads the phone again, and the list is read again after every fix. **U** shows the findings you hid at connect (below) again from the next connect; when the phone does not answer, U says it could not tell which phone this is and changes nothing. The list's scratch files sit in this window's `%TEMP%\dcx_<number>\fixlib` and go at Exit.

---

## What actually works vs. placebo

Android only reads a specific set of settings, properties and `device_config`
flags. Many "optimization scripts" set hundreds of made-up keys (e.g.
`persist.sys.cpu.governor`, `debug.cpufreq.max_freq`) that **Android never
reads** — they're stored but do nothing. DCX-neo focuses on commands with a **real, documented effect**:

- **`pm compile` / `pm bg-dexopt-job` / `pm art dexopt-packages` / `fstrim`** —
  maintenance; the **most noticeable** wins (chosen per Android version).
- **Animation scales** — the classic "make it feel faster" tweak.
- **`debug.hwui.renderer`** (`skiagl`/`skiavk`) — the actual HWUI renderer.
- **`angle_gl_driver_all_angle`** — the official ANGLE switch (real, but
  device-dependent — see the Gaming warning).
- **`min_refresh_rate` / `peak_refresh_rate`** — real refresh-rate control.
- **`wm size` / `wm density`** — real logical-resolution and DPI control
  (Display Scaler). Lowering the render resolution is a genuine, no-root way to
  gain GPU headroom and cut power draw; `wm size reset` / `wm density reset` fully revert it.
- **`deviceidle force-idle`, app hibernation** — real battery switches.
- **`cmd appops … RUN_ANY_IN_BACKGROUND ignore`, `pm uninstall -k --user 0`** —
  background restriction and debloat (App Manager; a removed system app can be
  restored, any other app is uninstalled). It has to be
  `RUN_ANY_IN_BACKGROUND`: Android checks the older `RUN_IN_BACKGROUND` only for
  apps targeting below Android 8. DCX-neo sets both.
- **`clock_seconds`, `icon_blacklist`, `sysui_qs_tiles`** — real SystemUI
  tunables. SystemUI *observes* these keys, so they apply live with no restart
  (the tile list still reads `sysui_qs_tiles` on current AOSP).
- **`audio_safe_volume_state`** — real, but honestly **per-boot**; Android
  re-arms it at every boot (see [Tweaks](#tweaks)).

> **Not every toggle is effective.** The **Account Sync** switch writes
> `master_sync_status`, a **placebo on modern Android**: nothing reads it.
> The real master-sync state lives in the sync framework
> (`adb shell dumpsys content` → *Auto sync*), which `settings` can't reach
> without root. It's kept only so Backup/Restore round-trips the value. The
> **Voice Hotword** switch is the same kind: `hotword_detection_enabled` is a
> Wear OS key in Android's source, and *Hey Google* on a phone is a Google app
> setting (Hey Google & Voice Match).

> **Other honesty labels (Battery / Gaming / Optimize):** Samsung **Motion**
> is OEM-only. **ZRAM** is a boot preference (may no-op). **Wi-Fi/BT scan**
> is not an OEM “auto Wi-Fi” switch. The SurfaceFlinger Hz profiles are retired
> (they could not take effect). **Performance props** are a debug/OEM dump.

> **Some famous tweaks are dead, and DCX-neo won't ship them as decoration.**
> `policy_control` (the old immersive-mode key) — the framework class behind it
> is **gone from AOSP**, so on Android 11+ it stores fine and does nothing.
> `sysui_qqs_count` — modern SystemUI no longer reads it.
> `persist.log.tag "*:S"` looks like a universal log silencer and is not one:
> liblog reads only the **first character** of the property as a level letter.
> `*` is not a level letter, so the whole value is ignored. A bare `S` does
> work, but it silences crash logs along with everything else, so DCX-neo
> does not set it for you. Tethering flags sit behind carrier entitlement
> checks that `settings` can't touch. All three would look like features and
> be placebo, so they aren't in the menus. If you want them anyway,
> **Settings Tools → Explorer** will write them. Explorer accepts key names
> made of letters, digits and `_ . -`, and values made of letters, digits and
> `_ . , : / = + -`. A value containing spaces, `*`, `{` or `"` has to go in
> through `adb shell settings put` by hand.

> **And some tweaks are removed because they're harmful, not because they're
> fake.** DCX-neo no longer writes `debug.sqlite.journalmode OFF`,
> `debug.sqlite.syncmode OFF` or `debug.sqlite.wal.syncmode OFF` (they were in
> Battery → **Logs Off** and Gaming → **Performance props**), nor Logs Off's
> `sqlite_compatibility_wal_flags` with `wal_syncmode=OFF`, which does the same
> on Android 9 and nothing on 10 and newer (Logs On deletes it). Those switch off
> SQLite's durability for **every database on the device**. `journalmode=OFF`
> removes the rollback journal, so a transaction interrupted by a crash, a
> kernel panic or a battery pull can't be rolled back and leaves a
> **corrupt database**. `syncmode=OFF` and its WAL counterpart stop SQLite
> calling `fsync`, so data an app believes is committed can vanish. You'd be
> trading contacts, messages and app state for write throughput you won't
> notice. `debug.sqlite.journalsizelimit` stays: it only caps the journal
> **file size** after commit and costs nothing in integrity. Both revert paths
> (Logs On, Performance Off) now clear the three props, so if you ran an older
> DCX-neo and haven't rebooted, either one restores `fsync` immediately. Same
> reasoning already retired `debug.force_low_ram` from Logs Off and the
> vsync-disabling props from Performance Mode.

> CPU/GPU frequency and governor changes are **not** possible via `setprop` —
> they live in kernel sysfs and need **root**. Neither is the **speaker
> amplifier ceiling**: the engineering-menu "max volume" sliders edit vendor
> gain tables, root only. DCX-neo doesn't pretend otherwise.

---

## Persistence & root

- `settings put` and `device_config put` values (animation scales, refresh
  rate, ANGLE, sync, hotword…) **persist** across reboots without root. The
  exception is **Android 14+**, where most `device_config put` writes from
  the shell need root. DCX-neo warns once when that applies.
  `device_config set_sync_disabled_for_tests` is covered by Backup/Restore.
- `setprop`-based changes (e.g. GPU renderer) apply immediately but **reset on
  reboot**; making them permanent needs root (Magisk module or `build.prop`).
- **Android 14+** routes dexopt through **ART Service**; DCX-neo detects this
  at startup and adjusts the compile/dexopt commands automatically (details in
  [Optimize Android](#optimize-android)).
- Two keys are **deliberately not permanent**, because Android won't let them
  be: the **volume cap** is re-armed at every boot, and **freeform windows**
  need a reboot to take effect at all. For the first, arm a **Profile** under
  [Profiles](#profiles) → **Re-apply after reboot**: after a reboot, when DCX-neo
  starts or you leave Wireless ADB, it checks it and re-applies what drifted once you press Y.
  Android reads the volume-cap key only while it boots, so this keeps the *next*
  boot uncapped. That is the no-root, no-daemon equivalent of SetEdit's on-device
  boot queue.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| **One app's notifications arrive late or not at all** | Battery → page 2 → **D App check** (also Shell & Tools → 7, card 13; card 1 there covers Play services itself). It shows whether the app is force-stopped (Kill all, Force stop), paused, hibernated, Restricted, in a rare or restricted standby bucket, or has no notification permission. It fixes Android's own settings from the same screen. A phone maker's battery manager is outside what adb can see. |
| **"ADB not found"** on launch | Install Platform Tools and add to `PATH`, or put `adb.exe` in an `adb\` folder next to `DCX-neo.bat`. |
| **A Windows user name in Cyrillic (or another script): pairing, connecting or a check says it failed although adb did it** | Fixed. With the system locale set to English (*Language for non-Unicode programs*), Windows' `findstr` cannot open a file whose path holds such letters, and DCX-neo keeps its scratch files under your user folder. It now reads them in a way that works with any user name. |
| **"No authorised device found"** | Enable USB debugging, replug, tap **Allow** on the phone. Check `adb devices` shows `device` (not `unauthorized`). No cable? Press **[W]** for Wireless ADB. |
| **Stuck in the paginated report view — Q works but 0 does nothing** | By design. The paginated view is Windows' own **MORE** pager, which only knows its own keys: **SPACE** next page, **ENTER** one line, **Q** quit; `0` is a DCX-neo *menu* key. Both report screens spell the keys out before paging and keep them in the window title, visible on every page. |
| **CheckSetting / Wake-Lock Audit look frozen while generating** | Partly by design. The report is ~50 device queries (≈8 s) and ~5 dumps (≈5 s), and batch cannot take a keypress mid-run, so the window can't respond until it finishes. It says so up front and prints step-by-step progress (`[3/6] display and graphics…`). There is no mid-run abort; close the window if you must. |
| **DeviceConfig server sync shows "none" / always warns the change didn't apply** | Some builds (EMUI 14 included) implement the setter but not the getter — `get_sync_disabled_for_tests` answers *"Invalid command"*. Older DCX-neo read that as `none`: it showed a mode it never read, reported a failure it couldn't know about, and **Backup wrote a restore line for a value it never captured**. It now says the value is unreadable, reports `[NOTE] cannot confirm` instead of a false warning, and skips the key in Backup. |
| **Bootloader info waits, then says no phone is in fastboot mode** | Windows has no driver for the bootloader mode; Device Manager shows the phone under *Other devices*. Install Google's USB Driver (Pixel) or the maker's driver. To leave the bootloader, pick *Start* with the volume keys and press power. |
| **Sideload said exit 0, but the phone shows an error** | In sideload mode recovery reports success to adb whatever the install did. The phone's screen and the build check after the reboot are the result. |
| **The Undo hub said *Restored N settings, none failed* while a `device_config` value had not stuck** | The count is what the phone accepted. On Android 14+ without root a `device_config` write can be accepted and not kept, so after such a run the hub now says so, as Restore already did. |
| **QR code: the phone keeps showing *Pairing*, or DCX-neo never sees it** | Disconnect any VPN (AmneziaVPN's KillSwitch is on by default and blocks the whole home network), press **R** for a new code, then **I** and type the IP from the phone's *Wireless debugging* screen: the lines under the code say whether this PC can reach it. In a virtual machine, **I** or a bridged network adapter. Paired but not connected: type the port from the phone's main *Wireless debugging* screen when DCX-neo asks. |
| **Wireless connect says "failed to connect to", or ends in (10061) / (10060)** | *failed to connect to* means an Android 11+ phone does not trust this PC. Wireless ADB marks it **pair again**: open *Pair device with pairing code* on the phone and type its number. (10061) or (10060) means nothing answered. The port changes on reboot or re-toggle, and **R** reads it fresh. *failed to authenticate* is the `adb tcpip` case: tap **Allow** on the phone. |
| **A game looks blurry or wrong after Game Mode** | Gaming → **Game Mode** → **Reset**, then open the game again. |
| **Something feels broken after tweaking** | **Shell & Tools → 7 Fix a broken feature** checks for the leftovers a reboot does not clear (Play services or the Play Store disabled, animations at 0, a resolution override, silenced logs, battery limits …) and fixes them with an undo. Live tweaks reset on **Reboot**. |
| **A tweak "didn't do anything"** | Read the value back via **CheckSetting** (graphics: `dumpsys gfxinfo <pkg> \| findstr Pipeline`). Some keys need root or a newer Android. |
| **Force Doze "did nothing" / the device stayed awake** | Doze only holds when the phone is **unplugged**, and the adb cable counts as charging. *Force* sends `dumpsys battery unplug` **before** `deviceidle force-idle`, and *Undo* pairs `deviceidle unforce` with `dumpsys battery reset`. While forced, the phone stays in doze even when unlocked or charging, and the battery UI shows a spoofed *unplugged* state with the level frozen, until you pick **Undo** or reboot. If Android refuses (`Unable to go deep idle`, as on a ROM with Doze turned off), DCX-neo says so and puts the battery state back at once. Both options refuse if no device is attached. Some ROMs (e.g. EMUI) run their own power management that can override AOSP doze — if state stays `ACTIVE`, that's the ROM, not DCX-neo. |
| **Most apps crash after enabling ANGLE** | Common on non-Pixel GPUs; **a reboot won't help** (it persists). Gaming → Force ANGLE → **Disable**/**Delete**. |
| **Name lookups stopped working after setting Private DNS** | Some networks (hotel/captive portals, some corporate Wi-Fi, a few mobile carriers) block outbound DNS-over-TLS, and Android then fails lookups rather than falling back. Gaming → **TCP / DNS / network mode** → **Private DNS** → **Automatic (device default)** puts it straight back, without **Revert**, which would also drop the TCP hint and network mode. |
| **Wi-Fi died after TCP / DNS / network mode (old Network Boost)** | Gaming → **TCP / DNS / network mode** → **Revert** (clears any old Wi-Fi keys). |
| **ART Service printed a wall of text** | Not errors — older versions dumped a line per package. Current builds show a summary of packages optimised and packages with a failure, then only real failures: the first 15, and how many more it withheld. A few failures are normal. |
| **A Tweaks change wasn't in the undo script / "this change will NOT be recorded"** | Older versions could let a failed in-place rewrite silently empty a populated undo script. A rewrite must now still carry its `:dcx_main` label, and the original is kept on any doubt. DCX-neo **says so** when a write won't be undoable. If you see that warning, check `%USERPROFILE%\dcx_backups` isn't blocked by antivirus or Controlled Folder Access. |
| **"Unknown option: --compile-layouts" / "Unknown command"** | Expected outside Android 10–13: the option exists only there (it is gone on 14+ under ART Service). DCX-neo skips it automatically and continues. On 10–13 pm always refuses some privileged apps and reports a failure for them; DCX-neo says the step compiled what Android allows and keeps that list. |
| **Bootloop / something broke after debloat** | Boot to recovery and **factory reset** restores every removed system app (they're never deleted from `/system`). To revert a single one, use **App Mgr → Restore** (Android 8+). |
| **Volume cap is back after a reboot** | By design, not a bug — Android re-writes `audio_safe_volume_state` to *active* at boot on a capped device, and reads it only while booting. Re-apply it (it takes effect from the next boot), or arm a **Profile** holding it (Settings Tools → 3 → Re-apply after reboot). |
| **Apply says `wanted X, phone reports Y (adb exit 0)`** | The phone accepted the write and kept its own value. Some skins manage that key themselves. Older DCX-neo counted this as landed. |
| **Dark theme won't switch** | Some ROMs lock night mode and the service ignores the request **silently**. The readout on the Night screen is the device's own answer — if it doesn't move, the ROM refused. |
| **A quick-settings tile I added never appeared** | The spec was wrong. SystemUI drops unknown tile specs instead of breaking the panel, so a typo costs you the tile quietly. Use the names listed on the Tile editor screen. |
| **Clock seconds / battery percent did nothing** | Heavily skinned status bars (some OneUI, EMUI) don't read the AOSP keys. The key is set; the skin ignores it. Nothing to fix. |
| **Freeform windows did nothing** | It needs a **reboot** — it's a developer-options key. The screen offers one and asks first. |
| **A profile line was skipped when I applied it** | Deliberate. Profiles are hand-editable, so every line is re-validated: a bad namespace, key or value prints `skip - …` and the rest of the profile still runs. A line holding `%`, `!` or `^` is skipped too. Older DCX-neo versions saved such values, and applying them sent the PC's variables to the phone: a phone value `wifi,%USERDOMAIN%bt` went back with this PC's domain name in the middle. Saving the profile again from the phone writes a `#` line for that key instead. |
| **Want to undo everything** | **Restore** a backup, or run the undo script a Tweaks/Explorer write left in `dcx_backups\`, or reboot for non-persistent changes. |
| **The SurfaceFlinger Hz profiles, and Auto Setup's SurfaceFlinger step, are gone** | Retired, not broken. They wrote `debug.sf.*` values that SurfaceFlinger reads only when it starts. Without root, the only restart is a reboot, and a reboot clears those values first. So they changed nothing, while saying *Done*. **Optimize → SurfaceFlinger offsets → Remove** still clears values an older DCX-neo set. |
| **Colours / alignment look wrong** | Use Windows Terminal or a recent `cmd.exe`; very old consoles don't render ANSI colours or box characters. |
| **In Windows Terminal the logo was drawn over the main menu or Tweaks, or the prompt landed on a menu row** | Fixed. DCX-neo sizes the window to 100×37 only in a classic console window. Windows Terminal ignores that request and keeps the tab's own size, so the resize only made the console behind the tab disagree with what the tab shows. Screens taller than the tab then came out rows off. The main menu now fits Windows Terminal's default 30-row tab whole, so its logo animates there. A screen taller than the tab (Tweaks needs 35 rows) scrolls its top away, and the logo holds still there. To see such screens whole and animated, give the tab more rows (Settings → Startup → Launch size). |

### Fixed in earlier versions

Bugs that older DCX-neo builds had, one line each; a file from an old build may still show the symptom, and the fix says what to do with it.

| Problem | What changed |
|---|---|
| **Backup, Diagnostic Report and Wake-Lock Audit ended DCX on a PC whose short date holds the weekday in parentheses** | Their header pasted `%date%` into a parenthesised block as cmd parsed it, so a `)` in the date ended the block and the window with it, and Backup left a header-only file. The date is now read late, after the block is parsed. |
| **The cache wipe ran when its input had ended** | `choice` returns 255 when its input ends, and the confirm read anything from 2 up as Yes. Only Y wipes now; Ctrl+C, C and an ended input cancel. |
| **A restore file stopped at one skipped value and reported 255 failed writes** | A value holding a double quote goes into the file as a comment; one that also held a percent-tilde ended the file there, because cmd expands comment lines too. Percent signs are now doubled in that comment, as in the live lines. |
| **Old animation folders piled up when `TEMP` ends in a backslash** | `forfiles /p "R:\"` reads the closing quote as escaped and fails quietly. The sweep now runs from inside `TEMP`. |
| **With no System32 on `PATH`, the first lines printed *not recognized* for `chcp` and `mode`, and the console kept its old code page** | Both run before DCX puts System32 first on its own `PATH`; they now run by their full path. |
| **A `!NAME!` in a phone's text showed this PC's variable on screen** | The load line under the logo and the brand line of Suggested bloatware copied phone text with delayed expansion on, which expands `!COMPUTERNAME!` to the PC's name. Both now read it with delayed expansion off and show it from a variable, which an expansion does not scan again, in shared routines. |
| **Restore or Undo dropped a `!` from a value it put back, and still said `[OK]`** | On a PC where cmd's delayed expansion is switched on in the registry (*Command Processor*), the generated file ran with it on. Its files now run with it off, as they were written, and without a cmd *AutoRun*. Old files: add `DisableDelayedExpansion` after `setlocal` on their second line. |
| **QR pairing always said *The QR code could not be made* for a Windows user named in Cyrillic** | With an English system locale, the C# compiler cannot work in a temp folder outside the ANSI code page. The code is now compiled in a fresh folder under Windows' own Temp, removed afterwards; that also works for a user who is not an administrator. |
| **Replacing a read-only profile said *Saved*, and a phone that dropped mid-save deleted the profile** | A failed write sets no error in cmd. A save now writes a new file, checks it, and only then replaces the old one; a profile that cannot be replaced is reported, and a failed save leaves the old one as it was. A save stopped by closing the window can leave a `.pf_new_*.tmp` file in the profiles folder; a later save removes it once its date is two days back. |
| **After about 34 backups, Restore pushed the newest ones off the top of the window** | A classic window holds 37 rows and no scrollback. Restore pages 17 backups at a time and the profile pickers 23, with **M** for more; the numbers stay. |
| **A profile saved as *Unicode* applied nothing, with no reason given** | Profiles are read through `type`, which turns a file saved as *Unicode* (UTF-16 little-endian) into plain lines; a UTF-8 BOM in front of the first line is passed over. A file still unreadable, such as *Unicode big endian*, says to save it as UTF-8 or ANSI. |
| **Opening Logcat capture could drop every adb connection** | It stops a recording a closed window left running. Windows reuses process numbers, so the number in the leftover file could belong to the adb server by then. Only a process that started before that file was written is stopped now. |
| **A typed address like `192.168.1.010:5555` was passed to adb** | Windows reads `010` as octal 8, and adb could not resolve it. The hub takes plain decimal octets from 0 to 255, as sincript does, and says it did not understand anything else. |
| **The logo kept glitching after Ctrl+C at a menu in a window kept open** | The round now ends once *Terminate batch job (Y/N)?* is answered. The hidden PowerShell ends within five minutes, and a later start removes the folder it leaves once it is dated before today. |
| **A screen could hang on a PC whose `PATH` puts a Git Bash or MSYS bin folder before `System32`** | Such a `PATH` hands the script GNU `find`, `sort` and `timeout`. GNU `find` reads the line-count idiom `find /c /v ""` as a search of the `C:` drive and walks it. DCX-neo now puts `%SystemRoot%\System32` first on its own `PATH` at startup, for its own process only. The bundled `adb\` still goes in front of `System32`. |
| **"ADB not found" even though `adb\` is right there next to `DCX-neo.bat`** | DCX-neo put the bundled `adb\` on `PATH` instead of trusting the current directory, which hardened images (`NoDefaultCurrentDirectoryInExePath=1`) do not search. |
| **"ADB not found", or the wrong adb, when DCX-neo's folder name holds a `!`** | Its own folder, `%CD%` and `%PATH%` are captured before delayed expansion goes on and read late. A folder holding `;` goes on `PATH` in quotes. Backups embed the adb path intact. |
| **A backup or undo `.bat` stops at once with *The syntax of the command is incorrect.*** | A `%` in DCX-neo's folder name is doubled when the adb path is written into the file. An `&` no longer splits its *Using adb:* line. Old files: double each `%` on the `set "ADB=…"` line. |
| **A backup or undo `.bat` says *This file was taken from device …, which is not attached* — and lists that device as attached right under it** | The device check's `for /f` lost the adb path's quotes in its second cmd. The line now carries them twice and reads `ADB` from the environment. Still open: a `!` in the path on a PC with delayed expansion on by default. |
| **Backup ends in *Backup FAILED*, or Undo, Snapshots, Profiles, CheckSetting or the Restore preview go wrong, when the Windows user name holds a `!`, `%`, `^`, `&` or `)`** | The profile folders are captured once before delayed expansion and read late everywhere. Files go to routines by variable name, and child cmds read paths from their own environment. The folders did not move. |
| **Two DCX-neo windows (two phones): Debloat listed the other phone's apps and sent their removal to this one; the Restore preview or report Diff showed the other phone** | Each window keeps its scratch files in its own `%TEMP%\dcx_<number>` folder, removed by Exit. Diff remembers the last report per phone. |
| **CheckSetting / Wake-Lock Audit ignored keypresses and had no way out** | Both report menus re-ask in place like every other menu and take **0** or **Q** as Back. |
| **"Clear"/"Remove"/"On" said it worked but the property was still set** | `setprop KEY ""` clears nothing (cmd strips the quotes); the four affected features send `''`. |
| **DCX-neo closed by itself right after detecting the device — the main menu never appeared** | The script fell through into `:pick_device` a second time, whose `exit /b` ended it; one `goto` fixed it. |
| **Enable over USB said *You can unplug the cable now* when the Wi-Fi connect had failed** | `adb connect` exits 0 either way; DCX-neo now reads adb's own *connected to* line. |
| **Back to USB said *Done* while the phone stayed on Wi-Fi** | `adb usb` exits 0 whenever the phone answers; DCX-neo now checks `adb devices` afterwards and says when a Wi-Fi connection is still listed. |
| **A step said it worked although the phone had stopped answering** | Background dexopt, *GMS on* and the settings deletes now need the phone's own answer before they count. |
| **On Android 6 and older, a change showed `[+]` for a command the phone does not have** | Those versions report exit 0 for everything. Such steps are marked *not confirmed*, and two screens say which Android they need. |
| **A Display Scaler width or density with a stray `^` closed DCX-neo** | The digit check ran through a pipe that dropped the caret; it is pipe-free now and refuses it. |
| **The header said *via USB* for a phone on Wi-Fi** | A self-reconnecting phone is named `adb-<serial>-<id>._adb-tls-connect._tcp`; the header, the picker and Power Saver recognise both forms. |
| **Restore refused a backup of this very phone, saying it came from another device** | Backups record the phone's own serial (`ro.serialno`), not only the adb connection name, so USB and Wi-Fi backups are interchangeable. |
| **The Restore preview said *Would change: nothing* when the phone had not answered** | Lines are compared whole (a 512-character line used to pass), and with nothing read the preview says so. |
| **Auto Setup said *Done 5/5* and posted *Auto Setup Is Complete* whatever happened** | Every step is checked and counted; the notification is posted only when nothing failed. |
| **Running the session undo after switching phones touched the wrong phone** | Each phone or connection has its own undo file; a key that got no answer at first is captured at its next write. |
| **Hibernate App removed the app's pinned shortcuts and its battery exemption for good** | It asks before clearing shortcuts and records the app's background app-ops and battery exemption in the session undo first. |
| **Per-app Heavy or Hibernate App said *Undo can put it back*, and Undo restored nothing** | The capture helper wrote into App check's folder, which did not exist elsewhere. It now has its own folder and marks a value only once it has it. |
| **An app's background mode or the DeviceConfig sync mode was missing from the session undo after a Wi-Fi hiccup** | An unanswered read is unmarked, so the next change records it. |
| **Set App To Stock left the app at `unrestricted`, with restart backoff off** | Stock writes Android's default `adaptive_bucket` and turns restart backoff back on. |
| **Network mode *LTE only* still allowed 3G, and *5G preferred* had no 5G** | They write Android's own 11 and 26, and network-mode and Private DNS changes go to the session undo first. |
| **A custom Private DNS hostname with a stray `"` ended in *The syntax of the command is incorrect.*** | A hostname or package name holding a quote is refused. |
| **Performance Off deleted values with no way back, and On made Doze start sooner** | Off records each deleted key first and reads its deletes back. On records its nine keys and no longer writes a 5-minute `inactive_to`. |
| **Per-app Medium and Unrestrict always ended in `[WARN]` before Android 14** | The restriction-level step needs Android 14 and is skipped below it, with a note. |
| **fstrim, the Doze system list and *Log for user apps* reported success they had not checked** | fstrim's result is counted, each Doze removal counts only when the phone took it, and *Log for user apps* names its Android 11 requirement. |
| **A typed value or key ending in `^` was cut short or merged with the next line** | Values and keys holding a `^` are refused; a profile line holding one is skipped. |
| **Saving a profile replaced a hand-trimmed one, or saved nothing** | Saving over an existing name asks first, a save with no values keeps no file, and a Tweaks-only profile holds all its keys. |
| **Watch a key, snapshots and the quick-settings Add took a silent phone for an answer** | Watch reports an unanswered poll, an empty snapshot is not kept, and Add refuses a tile list it could not split. |
| **Freeform windows → 6 rebooted the phone at once** | It asks first, like every other reboot. |
| **Background dexopt counted more packages than it optimised** | ART prints one line per dex file; the counts are per package now. |
| **The DeviceConfig sync verdict vanished at once** | The screen waits for a key before it redraws. |
| **After Exit the console showed broken letters, the phone was told a restart undoes everything, or `%TEMP%\dcx_<number>` stayed** | Exit puts the code page back and removes its scratch files. The notification says most settings stay after a restart. |
| **The header uptime read `3:45, 0 users,` or `12 min, 0`** | It reads `/proc/uptime` instead of `uptime`'s wording. |
| **A screen said a package was not installed, or *None of this group's packages are installed*, after the phone dropped** | Every installed-check asks for a list that ends with a marker line. A missing marker means the phone did not answer, which is reported and counted. |
| **Settings explorer showed `null` for a key, or an empty table, when the phone had stopped answering** | An empty read is reported as no answer and nothing is written. The icon editor and tile remover refuse a list they could not read. |
| **Game Mode on Android 12 closed the game with no warning** | Android 12's render-scale command closes the app; **Set** and **Reset** ask first there too. |
| **The game performance monitor's stop-time errors vanished, and *no frames* blamed the game** | The errors wait for a key, and a lost phone is named first. |
| **Aggressive saver On or Off lost a battery list you had set** | `battery_saver_constants`, `battery_tip_constants` and the two flags go to the session undo first. |
| **Restore listed a renamed backup without its `!`, `%` or `^`, then could not find it** | Names are listed and picked from a file with delayed expansion off. |
| **The command library's favourites error flashed by** | It waits for a key. |
| **CheckSetting report or Wake-Lock Audit saved empty / blank** | A bare `)` in an echo annotation closed the redirected block; annotations are escaped. |
| **CheckSetting/Wake-Lock report shows `can't create nul` / `findstr` errors, or a blank section** | The filtering runs Android-side with `grep`; *Show summary only* no longer hands carets and `findstr` to the phone. |
| **Box characters / logo turn into `?????` after a report or backup (until relaunch)** | The timestamp is built in cmd, and the two PowerShell helpers run `chcp 65001` right afterwards. |
| **First apply in a menu jumps back without pausing (second time is fine)** | Every `adb shell` before a pause reads stdin from `nul`. |
| **DeviceConfig flags stopped updating after Logs Off / Sync Off** | `set_sync_disabled_for_tests persistent` lives only under **Tweaks → DeviceConfig server sync**; *Allow sync (none)* undoes a leftover freeze. |
| **QS tile Add/Remove crashed or wrecked the list on Huawei/OEM** | Lists with `custom(pkg/cls)` tokens are split paren-aware and written with shell quoting. |
| **App-hibernation crashed the script when I typed a package name** | A `)` in the name closed a `for` block; the in-loop use is late-expanded. |
| **Clear Caches said "complete" but nothing was wiped** | It probes for root first and says *Root is not available - nothing was wiped*. |
| **Clear Last Used printed a wall of `No shell command implementation`** | The per-package error of a missing `usagestats` subcommand is suppressed Android-side. |
| **A restore said it worked when it didn't / partially failed** | Backup files count what landed and report `[OK] n restored` or `[WARN] n restored, m FAILED`, and re-check the device afterwards. |
| **Clear Last Used / Log for user apps took ~30 seconds** | The per-package loops run inside one device shell session. |
| **App Manager → List installed packages showed an old list** | Invalid input re-asks, the file is cleared before each dump, and an empty result says so. |
| **DCX-neo said a package was installed when it wasn't (or acted on the wrong one)** | All ten installed-checks match the whole line after `find /v ""` normalises adb's LF-only output. |
| **Back from Clear Cache landed in the wrong menu** | Each screen's Back returns to the one it came from; a finished trim or wipe goes to Optimize Android. |
| **A backup restored a shortened value** | The capture helpers read with delayed expansion off, so a `!` survives. Re-run **Backup** for a clean file. |
| **Logs On didn't fully undo Logs Off** | `persist.debug.trace_layouts` is reverted, and Logs Off no longer deletes `gpu_debug_layers`. |
| **A value with `&` or `\|` was accepted by a prompt that should have rejected it** | The charset checks are pipe-free (`for /f "delims=…"`), and every prompt runs `:_tw_safechk` first. |
| **The device line was cut short, or an error followed the model, brand or CPU load** | Phone text is read late (`!…!`), and with delayed expansion off where it goes back to the phone. Digits are checked before use, and the pipes that re-parsed it are gone. |
| **A screen said *Done* or *Applied*, but nothing had changed** | Every write on those screens is read back or counted by adb's exit code, and ends in `[OK]` or a `[WARN]` naming what failed. |
| **A backup or undo `.bat` opened by double-click restored garbage into a setting with Cyrillic or other non-ASCII letters, or said *adb.exe not found* when DCX-neo sits in such a folder** | Generated files switch to UTF-8 on their second line and put the code page back at the end. Old files: run them from **Restore**, or add `chcp 65001 >nul` as the second line. |
| **A diff showed broken letters, like `Теле�?он`** | The diffs no longer use `fc`; they list the lines only in each file, read and written as UTF-8. |
| **Kill all stopped my keyboard, launcher or accessibility service — or an alarm did not ring** | It skips the keyboard, the launcher, the accessibility services and the default dialer and SMS app. It lists what it will stop and does nothing without **Y**. |
| **DCX-neo used a whole CPU core and never ended when it was started with its input redirected** | Empty answers in a row are counted; at 100 it says the input looks closed and stops. |
| **Benchmark storage numbers were far too fast** | The write is flushed and the read no longer comes from RAM (see [Benchmark](#benchmark)). |
| **UI size "100 %" doubled the UI after a resolution preset** | It applies the density it shows. |
| **A package name with odd characters did something strange, or the window closed** | Every use is late-expanded and a charset check runs before the name reaches adb. |
| **Backup/undo `.bat` flashes and closes / says `Add was unexpected at this time.`** | Help text uses `[1]`/`[2]`/`[3]`, helpers sit before `:dcx_main`, and the file always pauses unless `/nopause`. |
| **Running undo/restore from DCX-neo closed the whole DCX-neo window** | Those scripts run through `cmd /c … /nopause`. |
| **Standalone backup/undo can’t find adb / restores nothing** | Scripts embed DCX-neo's `adb.exe` path and print `[ERROR]` and wait when adb is missing. |
| **Every command says `more than one device/emulator`** | DCX-neo sets `ANDROID_SERIAL` to the device you pick on startup; in **Wireless ADB** a phone's number makes it the one in use. |

---

## Credits

- **AnOrmaluser12** — original author ([@AnOrmaluser12](https://github.com/AnOrmaluser12))
- **S1nt3r** — updates and fixes
- **aShellYou** — ideas for the package picker, wireless discovery, the command library and logcat capture

DCX-neo is provided **as-is, with no warranty**. You are responsible for any changes you apply to your device.

---

## License & Media Notice

This project's source code is licensed under the **GNU GPLv3**.

Exception: the image file [4152900.jpg] is excluded from the GPL-3.0 license.
It is owned by its respective creator and is included strictly for personal, non-commercial display. 
If you fork or reuse this project, you must remove or replace this image.
