# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The firmware (`PC_FW_VERSION` in `firmware/scope/pc_cmds.h`) and the mcp package (`mcp/pyproject.toml`)
share one version from the first tag on. A release tag `vX.Y.Z` requires both to read `X.Y.Z` and a non-empty
`## [X.Y.Z] - YYYY-MM-DD` section in this file. The user-facing release notes are written separately in
`docs/release-notes/X.Y.Z.md`; this file stays the development log. See `docs/releasing.md`.

## [Unreleased]

## [0.4.4] - 2026-11-30

A patch release on the same FPGA bitstream, 0x153F (protocol 1.32 unchanged): GitHub issue #5. User-facing notes:
`docs/release-notes/0.4.4.md`.

### Firmware

- A timing card without a value (Freq, Period, the widths, the duties on a record with fewer than three crossings)
  shows "---" in grey, where it read "no period" in the value's white (issue #5; owner chose the text and the grey).
  `UI_MEAS_NO_VALUE`, `ui_card_no_value`, `UI_CARD_DIM_COLOR` (2c9c2f7).

### Host (mcp)

- `scope_measures` and the agent guide name the new placeholder.

## [0.4.3] - 2026-11-27

A patch release on the same FPGA bitstream, 0x153F (protocol 1.32 unchanged): the Spectrum and Frequency response
cards behave as the Scope view's. User-facing notes: `docs/release-notes/0.4.3.md`.

### Firmware

- Spectrum and Frequency response: a tap on a card of a row with more cards than places expands it into rows stacked
  upward with "Show less" after the last, and a tap folds it again, as in the Scope view since 0.4.1; "+N more" was
  only a count there. The expanded state is the one setting of all three views (settings word 218). A tap on a card
  in the expanded rows does not zoom or pan the spectrum or move a Frequency response cursor (a72a915).

## [0.4.2] - 2026-11-27

A patch release on the same FPGA bitstream, 0x153F (protocol 1.32 unchanged): the follow-ups to GitHub issues #3 and
#4. User-facing notes: `docs/release-notes/0.4.2.md`.

### Firmware

- The trigger level at 50 mV/div with a DC offset set (issue #3 follow-up). The trace is drawn shifted by twice the
  offset's rows on that range and the trigger level was derived with the single shift, so the level sent to the FPGA
  and searched for in the record lay off the T pointer by the offset's rows: the scope triggered at another voltage
  than the pointer showed, and at 10 ns/div the crossing stood up to a sample off the H pointer (the reporter's 2 ns).
  `fpga_trigger_dcshift` gives the level the drawn shift, for the UI and the host's SET_TRIGGER. Bench, DC offset
  -60 at 500 mV/div 10X: 10 to 28 px off at 10 ns/div before, within 5 px on the steep part of the edge after
  (4727a05).
- The expanded measurement cards are remembered (issue #4 follow-up): settings word 218, also across power-off, and
  the cards no longer fold by themselves when nothing overflows. Restore default settings folds them (0153528).

## [0.4.1] - 2026-11-26

A patch release on the same FPGA bitstream, 0x153F: GitHub issues #3 (trigger position) and #4 (measurement cards),
and protocol 1.32 with the cards from the host. User-facing notes: `docs/release-notes/0.4.1.md`.

### Protocol 1.32

- GET_MEASURES 0x0106 and SET_MEASURES 0x0107: the Scope view's measurement cards from the host (owner 2026-11-26,
  with GitHub issue #4). 28 bytes: Hide per channel and expanded as flags, and per channel the rank of each of the
  twelve measurements (0 off, else its place). SET takes the CH1 list, the CH2 list and the flags per a mask,
  renumbers the lists and answers the state. Only the screen changes: a pending host single stays armed and
  `settings_seq` does not step (`docs/protocol.md` row 75; 3198872).

### Host (mcp)

- `scope_measures`: reads the cards on the scope's screen or chooses and orders them per channel, hides a block,
  expands the rows. It reports the places each block has and how many of its cards are visible, so an agent can put
  the readings that matter in front of the person. `Scope.get_measures` / `set_measures`, `P.Measures`; the
  simulator models the lists (3198872).

### Firmware

- The trigger point is drawn on the H pointer (GitHub issue #3). The level crossing stood one to two samples plus up
  to two more to the right of the pointer: a few pixels at ordinary time bases, 1 to 15 px at 50 ns/div and 21 to
  96 px (up to two divisions) at 10 ns/div. Two causes, both from 1.00o5. The trace window started on a whole sample
  (`trig - 1 - ceil(pos / xpps)`) measured from the pointer icon's left edge; it now has a sub-sample phase and puts
  the crossing on the pointer's tip (`tbv_window_sub`, `TBV_POS_TIP`). And the trigger search compared samples two
  apart in steps of two; it now finds the two neighbouring samples around the level and where between them the level
  is crossed (`disp_trigger_frac`). Linear, interpolated, Dots and phosphor traces follow the phase. READ_TRACE's
  `sw_trigger_index` is the sample before the crossing (it could be one earlier before). Bench: at 10 ns/div the
  crossing stood 38 to 68 px right of the pointer, now within -4 to +8 px (33f5bcc).
- Measurement cards (GitHub issue #4). The six places of the Scope's row are shared: a channel alone on the row has
  all six (CH2 alone had three), and with both channels shown a block with more than three cards takes the places
  the other does not use. A tap on "+N more" (or any card of that channel) expands the blocks to every chosen card,
  in rows stacked upward over the trace, with "Show less" after the last card; a tap on the block folds them again
  (the place did nothing before). A tap on a card no longer reaches the plot behind it, where it changed V/div or
  the time base. The expanded state is not saved (438aac1, 8269287).

## [0.4.0] - 2026-11-25

A feature release on the same FPGA bitstream, 0x153F (protocol 1.31 unchanged): the interpolated 20 and 10 ns/div.
User-facing notes: `docs/release-notes/0.4.0.md`.

### Firmware

- 20 ns/div and 10 ns/div can be chosen at 200 MSa/s, by the zoom and in the ACQ menu (GitHub issue #2 follow-up).
  A division holds four or two samples there, so the scope draws the curve between the samples with sin(x)/x
  interpolation, as bench scopes do, and marks every real sample with a dot. The time/div is orange in the ACQ menu
  and in the top bar while the trace is interpolated. AUTO SET still stops at 50 ns/div. The 5 ns/div box, which
  could never be chosen, is gone from the menu. Dots and Bars trace styles draw as before (bd6c08e).

### Host (mcp)

- `scope_generator` and `scope_sweep` say what a load on the pin does to the readings: a load that is grounded on
  the probe clips returns through the BNC shells and the 100 Ohm between them and the scope's reference (R71,
  102 Ohm by multimeter), so nodes on the clips read 0.1 V per mA high at DC. With the generator at 1 kHz a x1 probe
  shows about 0.03 V per mA and a x10 probe 0.16 to 0.19 V per mA on every reading, rising over about 0.11 ms
  (bench 2026-11-24 and 25: the induction-imager session's captures, then range, x1 and multimeter checks with the
  owner). The Bode wiring text names the USB-ground wiring for a DUT with a DC path swept to 1 kHz or below. Guide
  section 5, the skill, `docs/mcp-tools.md`, `fpga/al3/README.md` "Changes" 2 (the return path traced on the
  schematic) (042cf10, 0be269a, 4fc2e34).
- While the scope's generator is on, whoever switched it on, every reading tool and `scope_get_config` add a short
  note that a load on the pin shifts the readings; `scope_profile`, the server's instructions and the descriptions
  of `scope_sweep` and `scope_bode_sweep` name it too. The user guide's Generator and Frequency response pages say
  it for the person at the scope (1041e5b).

## [0.3.5] - 2026-11-23

A patch release on the same FPGA bitstream, 0x153F, for the first issue reported on GitHub, with AUTO SET added to the
protocol (1.31, row 74) so an agent can press it.
User-facing notes: `docs/release-notes/0.3.5.md`.

### Firmware

- AUTO SET no longer lands on 20 ns/div (it did for signals of about 10 MHz and up), a time/div the zoom and the ACQ
  menu do not offer: after zooming out there was no way back except AUTO SET again. AUTO SET now ends at the fastest
  time/div the scope offers, 50 ns/div at 200 MSa/s, and at every time/div it picks the same sample rate a tap zoom to
  that time/div would (issue #2, eb6ff29).
- Protocol 1.31: AUTO_SET (0x021B), the Scope view's AUTO SET button from the computer. The scope picks V/div, the
  trigger level and the time/div and answers when done; refused in roll mode, in a Spectrum view, in the waveform
  viewer and while a host capture is armed (`docs/protocol.md` row 74) (8ae113d).

### Host (mcp)

- New tool `scope_auto_set` (tier 2): presses the scope's AUTO SET and returns the settings it chose. `Scope.auto_set`
  in the client library; the simulator models the time base (8ae113d).

## [0.3.4] - 2026-11-13

A maintenance release on the same FPGA bitstream, 0x153F, from the owner's use of 0.3.3 (protocol 1.30, row 73 added).
User-facing notes: `docs/release-notes/0.3.4.md`.

### Firmware

- AUTO SET moved to the bottom of the right bar on every screen (Scope, Spectrum, Frequency response), swapping places
  with SAVE WAVE, which is now right under RUN/STOP. Pressing RUN/STOP many times when single triggering no longer
  risks an accidental AUTO SET. The waveform viewer's buttons are unchanged (0d17fa0).
- A sample rate set from the computer (MCP `scope_set_timebase`) now becomes the scope's own rate when it is one of
  the ACQ menu's rates (200 MSa/s .. 500 Sa/s in 1-2-5 steps): the ACQ menu shows it, the time/div moves to one that
  goes with it, and tapping the plot to zoom works from there. Before, the scope kept showing and zooming its previous
  rate (for example 200 MSa/s while the capture ran at 500 kSa/s). Other rates still run as before. Protocol row 73;
  GET_TIMEBASE then reports the time/div index instead of 0xFF (75b4565).

### Host (mcp)

- The simulator adopts a UI-rate divider the same way (protocol row 73) (75b4565).

## [0.3.3] - 2026-11-12

A maintenance release on the same FPGA bitstream, 0x153F, from an agent's bench session on a power board (protocol
1.30). User-facing notes: `docs/release-notes/0.3.3.md`. Per-branch history: `firmware/AGENTS.md` sections 103 and 104,
`mcp/AGENTS.md` "mcp-notes".

### Firmware

- The screen's times follow the sample rate a capture was really taken at: when a computer sets its own rate over USB
  (a raw divider), the ACQ chip shows that rate and what one division of the drawn trace lasts (for example 20MSa/s and
  5us/div under a 500KSa/s, 200us/div setting), and the time cursors, the Freq / Period / Width cards, the spectrum
  view and saved waveforms read the record's real times. Before, such captures, and the scope's own captures while that
  rate ran, were measured with the scope's setting (a 483 kHz signal read 76 us per period at 20 MSa/s) (f0afc17).
- A host's single capture that completed while the agent was away is no longer lost when the person presses RUN or
  STOP at the scope: the firmware keeps it until the next host ARM (copying the sample memory once, about 10 ms, when
  something else arms first) and READ_RAW / GET_CAPTURE_INFO read it with a KEPT flag; GET_STATUS says which capture is
  kept. Protocol 1.30. A plain read of the screen's last capture is served from that copy when it is the host's,
  instead of "UI capture running" or "ring overwritten" (e7934d4).

### Host (mcp)

- `scope_spectrum` no longer carries the caveat that a raw divider's capture is labelled with the UI time base's rate:
  the firmware reports the record's divider (ad5cbd2).
- `scope_fetch_waveform` returns the host's own armed single (capture_source `host_kept`) while the screen has moved on
  and nobody read it yet; `capture='latest'` / `'host'` choose explicitly. When the screen's capture has no raw words
  left (RUN waiting for a trigger, or STOP after it) it returns the processed trace the screen draws with a caveat
  instead of failing (also on older firmware). `scope_status` shows `host_capture_kept` (8df21bc).
- `preview_points` on `scope_capture`, `scope_fetch_waveform` and `scope_averaged_capture` sets the inline waveform
  (0 = none: a two-channel capture's result drops from 17 kB to 2 kB; the default is unchanged). `window` on
  `scope_capture` / `scope_fetch_waveform` now sets the span of the statistics (`stats_span`); the `.npz` holds the
  whole record (fbfbcf0).
- `scope_measure`: level `crossings` (times relative to the trigger with hysteresis and optional smoothing, t_sigma,
  the time between two levels), `source` = a saved `.npz`, and a frequency from the FFT peak when the crossings are
  irregular (`frequency_method` `fft_peak`, `frequency_resolution`; a buck ripple with switching spikes read null
  before) (4edb8cd, fbfbcf0). A crossing frequency with uneven intervals that differs from the FFT peak by more than
  2 % gives the FFT peak too, with the crossing value in `frequency_crossings` (the ripple read 5.4 % high at
  20 MSa/s on the bench) (0aa0758).
- `scope_status` is compact by default (no battery or link statistics; `detail=true` gives them) (fbfbcf0).
- New `scope_wait_for_event`: set an edge trigger and the record, arm and wait up to an hour with progress
  notifications for an event a person causes; returns statistics, the file and level crossings, leaves the scope in
  STOP on timeout and keeps a capture that completed at the timeout. `scope_acquisition_control(wait)` accepts up to
  60 s (fbfbcf0; simulator: `buck` signal, `Device.event`, 4750819).

## [0.3.2] - 2026-11-08

A maintenance release on the same FPGA bitstream, 0x153F. User-facing notes: `docs/release-notes/0.3.2.md`.

### Firmware

- Only the calibration dialog writes calibration data (owner decision): the ADC capture self-check's runtime guard,
  which moved a repeatedly flagged capture stage and stored the move in the calibration sector, is removed, and the
  self-check is a diagnostic only. It flags a core only when its chip partner counted at most 8 outliers (the signature
  of a garbled core); a busy signal, where both cores count, is not checkable and Diagnostics says "last capture too
  busy to check". On a 24.576 MHz clock 0.3.1 flagged most captures and moved and stored CH1's stage although the record
  was clean; a first fix with a relative limit (aa32e98) still flagged a 12.5 MHz square. "Flagged 3 times in a minute"
  still asks for Calibrate and no longer stops a Frequency response sweep (aa32e98, 80077b0).
- A generator frequency set over USB above 10 MHz no longer makes the next boot discard every saved setting: the
  generator menu and the saved-settings check now take the same 25 MHz limit as the USB command, and the menu keeps a
  stored 12.5 MHz instead of cutting it to 10 MHz (5b16ac3).
- The capture self-check no longer flags a clean fast edge whose sample-to-sample steps sit near its threshold (a
  12.5 MHz square at 100 mV/div was flagged and Calibrate advised): it now counts jumps over 48 codes, while the
  calibration wizard's training still counts at 32 (da5f22c).

### Host (mcp)

- `scope_health` and the capture caveats follow the new self-check rule and do not advise the calibration wizard for a
  0.3.1 flag on a busy signal (`flag_from_busy_signal`); `scope_counter` reports `firmware_frequency_hz` None with a
  caveat above 4.294967 MHz, where the firmware's millihertz field saturates (`frequency_hz` is exact), and warns when a
  valid count spans fewer than 24 codes (b5600b9, f1f0da7).
- `scope_health` says what the self-check's outlier counts count (jumps over 48 codes, 32 up to fw 0.3.1) (05fec9a).

### Releases

- A `vX.Y.Z` tag is published as a full release and becomes the latest release on GitHub; only `-rcN` dry runs are
  pre-releases (a99eb1d).
- A release attaches only the bitstream the firmware needs (raw and 1 MiB flash image); the older ones stay in
  `fpga/al3/dist` in the repository (7d41cf3).

## [0.3.1] - 2026-11-08

A maintenance release on the same FPGA bitstream, 0x153F. User-facing notes: `docs/release-notes/0.3.1.md`.

### Firmware

- The ACQ chip reads "ACQ" / "Roll" in roll mode, the word the rest of the UI uses; it read "Long" (f737cee).
- GET_TIMEBASE keeps a host's raw divider through a time/div snap: the FPGA's divider, not the UI table's, after a
  SET_TRIGGER total the UI's time/div does not fit (MCP battery finding 3, 101e056).
- GET_COUNTER and the cards use the counter with Filter Off below 200 MSa/s on FPGA 0x153F: a result stays GATED as
  information and is VALID while its high and low times are at least two samples and its edges span 1000 samples (a
  50 % signal up to fs / 4, 20 kSa/s and faster at the 100 ms gate). A signal above fs / 2 reads as its alias there,
  as it does in the trace (d27da9d).
- The calibration corrects each channel's zero for the other channel's range: the other channel's range relays moved
  it by about -1 / 0 / +1 code (bench 2026-11-08). The wizard's zero step measures the shift per range for each number
  of the other channel's relay coils on (about 4 s more, the other channel's relays click), stores it in sector 708 and
  every readout applies it (8-bit and 16-bit paths, the 16-bit trigger level, peak detect). A calibration saved before
  works as before, without the correction, until Calibrate is run again. Diagnostics > Calibration shows it in the
  "Other ch" column; GET_CAL 460 bytes, protocol 1.29 (94a64d0). The shift is measured and applied per clock class:
  at 200 MSa/s and with a filter it is about half the 2 MSa/s one, and the first build overcorrected there by up to half
  a code; the zero step takes about 6 s more, GET_CAL is 480 bytes (10026da, mcp 97b9fb2).

### Host (`mcp`)

- Protocol 1.29: `CalResp` decodes GET_CAL 432..459 (`xz_*`, `has_xz`, `xz16`, `describe_xz`); READ_RAW and 16-bit
  conversions add the zero shift for the other channel's range the capture was taken with (`channel_scale(...,
  other_range)`, GET_CAPTURE_INFO's ranges); `scope_calibration_info` reports `other_channel_relays`; the simulator models
  it (`SimConfig.xzero`) (07ac53e).

- `scope_self_test_loopback` judges medians over many captures, at 1 V/div, Filter Off: duty and swing at 10 kHz only, T4 by the
  fold method over 200 captures (d = +1), T5 against the pretrigger word + 1 +- 1, T7 reported as skipped on a build without
  FORCE; under a minute, and it restores the trigger type, the filter and the RUN state too (30afc1b).
- `fnirsi1013d-battery`: the `coreorder` group uses the fold method at every divider, 200 MSa/s included, and reads the wiring
  from the record: on the ladder CH2 is one SKIP, both probes on the post judge both channels; the moving-word metric is gone
  (f2e0878).
- Simulator: the Nth edge with an idle time waits for a gap as the FPGA does, so battery step T10 is judged there (05f5d62).
- `scope_mask_test` does not judge the time tolerance at a record's ends, where the trigger jitter shifts in what the
  reference never saw; `scope_sweep` measured at 62 steps / s in RUN and 64 in STOP without polls (3be7d70).
- Simulator: the default clock is `time.perf_counter` (the 15 ns generator commit on Windows with Python 3.12, ab93c0d).

## [0.3.0] - 2026-11-07

The first tagged release. The firmware (`PC_FW_VERSION`) and the mcp package share the version 0.3.0. The user-facing
release notes are `docs/release-notes/0.3.0.md`; the build-by-build history follows under "Development history". Every
firmware build was benched on one unit, the owner's AL3A10 (`docs/hardware-status.md`).

### Firmware (`firmware/scope`, from Atlan4 v1.00o5)

- USB control protocol 1.28 over USB CDC: framed, CRC-checked requests with shared test vectors (0.1.0, 9ffd7ba);
  shared control with the touch screen, no remote lock-out, the MCP chip in the top bar (0.2.0, d77298f). Link fixes:
  the FIFO layout (0.1.1, 5a8432b; 0.1.6, 697e1f6), the first request after opening the port (0.2.11, 1594918), the USB
  PHY tuning that never reached the PHY on the F1C100s (0.2.25, 85a113d), recovery after a long idle with an inferred
  resume and a soft reconnect (0.2.49, c20b657). Event log, link counters and a restart record for diagnosing the link
  (0.2.12-0.2.24).
- SD card: sector commands for persisting an image from the PC (0.2.2, 0d4d9bb); the write window ends at the FAT32
  partition, capped at sector 16384, and cards need the partition at 8 MiB or later (0.2.101, f2c53e7, f758b51).
- Spectrum analyser view (0.2.28, e6a7c4c): fixed-point FFT up to 4096 points with ARM assembly hot loops (0.2.31,
  0930c72), waterfall and density views (0.2.32, 83aa5b5), averaging and max hold (0.2.40, e595a0f), the 16-bit
  filtered records (0.2.34, 1a9a773), span-driven sample rate and pans that keep it (0.2.77, 52c1c76; 0.2.82, 9294f9e).
- MMU on with D-cache and write buffer: the 4096-point FFT from 10.96 to 2.72 ms (0.2.48, 8cdefda).
- FPGA decimation filters (boxcar, CIC2, CIC3; 0.2.30, b770356) and the compensation FIR (0.2.44, 2e0cd10), the Filter
  kept per mode with CIC2 in the Scope and CIC2+FIR in the Spectrum (0.2.64, 5818b5b).
- External trigger on the calibration pin (0.2.9, bebf901) and its pipeline offsets per bitstream (0.2.72, 7833312;
  0.2.79, 381dd8a).
- A stored settings record is validated at boot (whole record and field ranges); a bad or half-written one loads the
  defaults with the stored calibration kept, shows a notice, and nothing is saved before the boot has loaded: the
  power-off save could store a half-loaded record (bench 2026-11-04; fw-settings0, 896e21e). The last
  multi-bitstream code is gone (capture stages on every build, fixed ring geometry; fw-legacy2, 116898d).
- One firmware, one bitstream (owner 2026-10-20): the firmware runs only on the bitstream it is built for (0x153B in
  0.2.103, 0x153C in 0.2.104, 0x153D in 0.2.105, 0x153F in 0.3.0) and shows a full-screen notice with Diagnostics, Settings and USB
  drive
  on any other; the stock, Atlan4, EF2 and EP4 paths and the per-bitstream workarounds are gone (0.2.103, 1f13767;
  5c0ea67, fb3a28a); the notice answers its buttons after Diagnostics (f08b5b1). The firmware stops writing the
  registers 0x153C removed (43e2b0a, b10bc96, 19618eb).
- Trigger types on 0x153C and later: pulse width, Nth edge after an idle time and timeout on CH1, CH2 or EXT, and the
  trigger hold-off; SET_TRIGGER2, protocol 1.26 (0.2.104, c432354); the trigger menu's Type row (ae449b8) with larger
  - / + keys (06a7d24).
- Peak detect (0.2.104, ba6ce49): the ACQ Sample row and the peak bars (7098449, 4a93304, acc1884, 09dac96); Vmax,
  Vmin and Vpp read the peaks (0.2.105, 7c3ced0).
- Hardware counter (0.2.104, 4639122) feeding the Freq, Period, Width and Duty cards; level and hysteresis follow the
  signal (0.2.105, 241e4d1, 540e75b); with Filter Off at the divided rates its gates are marked GATED and the cards
  keep the record's measurement (0.2.105, ed6c283).
- Streaming logger over USB at 500 / 250 / 125 kS/s, protocol 1.27 (0.2.105, 2101a2c, ff3a1cb), and roll mode drawn
  from it, both channels (8e1458d, 827506f, 532f8af).
- The generator as a fractional square on the 200 MHz clock, glitch-free changes, the Frequency response on its
  period grid (0.2.105, 30fe638, 4743591, 4f12433, 5e5545f; c7a05e3, 78fc734, 990922e).
- ACQ menu: five-column grids (43e513a), Filter Off / Hi-Res / Anti-alias with Hi-Res and Anti-alias as the defaults
  (e5ad32d, 178af30), a sample rate tapped in STOP applies at the next RUN (c4025cf); USB drive screen with Back in
  the header (c2694f3) (all 0.2.105).
- Front-end relays written only on a change; a host setting, capture or RUN closes the Frequency response view first
  (0.2.105, 4ca4ea0, 7b797bd). The forced stop ends a capture at the auto-mode deadline (53551d4).
- Calibration: per-core zeros in two clock classes (v2, 0.2.43), per-core gains (v3, 0.2.45, c8f17bf), background
  tracking of the full-rate mismatch and common mode (v4, 0.2.50, 7cfc7f7, 93087b2), the four-screen wizard and the
  first-run screen (0.2.59, 95f440e, 5e8a5db), capture-stage training over a band of codes on 0x153A and later (0.2.79,
  381dd8a; 0.2.81, 3e5a2a1), noise limits of the open-input condition shared by the wizard and Diagnostics (0.2.100,
  5879193). In 0.2.105: no power-on tie-break, the trained clean set stored and a runtime guard for a repeatedly
  flagged core (76fbaa2, bfbb7ed); the training scores the captured data, not only the outlier counters (protocol
  1.28, b9eae5a, 8921016, 2f11674) and reads its own record (4ba6cf5, a0e0156); the two clock classes kept after a
  single-class trial (9c7f59d). For 0x153F the wizard trains one capture stage per chip, the set both cores share, and
  the runtime guard moves a chip, not a core (fw-153f, merge 53da95a); the stored format and GET_CAL's layout stay.
- Full-rate capture checks against garbled ADC cores: every 200 MSa/s capture checked and re-taken when garbled (0.2.62,
  9e7e53d), the 0x153A capture self-check and a repeated-flag warning (0.2.79, 0.2.81). The self-check runs after
  full-rate captures only: on Filter Off captures at the divided rates a real edge flagged a core and the guard moved
  the trained stages, which ended the device Bode sweep with reason 8 (fw-capgate, 2bdecac).
- Filter Off sample order: the firmware expects 0x153F, which holds the designed core order at every rate; the legacy
  EXT shift is 12 samples at dividers 0..3 on it, from the model, not benched (fw-153f, merge 53da95a, 72af746). The
  counter's GATED mark with Filter Off stays, although the count read right on the bench of 2026-11-07.
- Diagnostics (Menu > Diagnostics): identity, FPGA line, verdict tiles, calibration provenance, event log, a report on
  the card; GET_HEALTH and the stored restart record (0.2.52, b830434; 0.2.59, f95dbee); Restarts counts only crashes
  (0.2.100, 5879193).
- Digital phosphor view (0.2.46, 15f15e0), also in X-Y (0.2.56, a41ca39).
- Frequency response mode, the on-device Bode plot (0.2.66; redesigned 0.2.69, 5d262b7): AUTO SET that fails fast and
  ends in STOP (0.2.84, 9079725, 071c206; 0.2.86, a119035), range plans reused by repeated sweeps (0.2.87, 53447c4), CH2
  range Auto / Constant (0.2.93, d51979d; 0.2.94, 39213e7), points below the floor grey with a note (0.2.99, a590c1f).
- UX makeover: main menu, cards and chips (0.2.51), touch handles (0.2.54, 4bec0ff), Settings screen (0.2.55,
  66a3a70), CTRL page and fold-outs (0.2.56, a41ca39), polish batches (0.2.63, 0.2.68), Measurements v2 (0.2.65,
  8749ffe), slider-track overviews and tap to jump (0.2.73-0.2.74, a5c875e, de8f49c), time/div-driven sample rate
  (0.2.76, da24d91). Menus no longer offer what the hardware cannot do (0.2.6, 68f7868; removed in code 0.2.47,
  55960cf).
- Host requests close an open menu instead of answering E_BUSY (0.2.78, 0493025); read-only requests and READ_SCREEN
  are answered inside it (0.2.94, ce78bc9); screenshots over USB (0.2.70, 350823e).
- Capture correctness: auto trigger mode in the firmware (0.2.41, 0fd6a9c); the FPGA bus contract (one word late,
  record start, arm order; 0.2.72, 5f38d23); clipping judged per record (0.2.83, 51ab2a4); decimated records no longer
  saturated after a configuration change (0.2.88, 61af5dd, 1299f7a); auto-mode records no longer spliced on 0x1532-0x153A
  and a "may be spliced" flag (0.2.97, 49d99bf, dc35b9f; 0.2.98, d1f4e6b).
- ACQ Average is one behaviour, a true mean of N records within a 40 ms budget per pass (0.2.103, 1f13767).
- Reproducible images: the same commit gives the same sha256 in any checkout and in CI; the `PC_PROTOCOL=0` build and
  the byte-identical check against v1.00o5 removed (0.2.47, 473bd0b, 57d0d26, 8770209, 0f84761).

### FPGA (`fpga/al3`, AL3A10 only)

- Headless Anlogic TD flow that rebuilds Atlan4's 0x1532 byte for byte (e790a7d, 42c79dc).
- 0x1533 external trigger (526c969), 0x1534 decimation filters (6d4c8ad), 0x1535 compensation FIR (e2aec2e), 0x1536
  segmented capture and hardware averaging (27c0c75, unbenched).
- 0x1537, 0x1538 and 0x1539 (c15981e, ce943bf, b4bd8b0): encode phase, encode check and MCU readout fixes, each
  superseded on the bench and withdrawn.
- 0x153A (f735fae): ADC data captured in IOB registers at a trainable stage per core, with a capture self-check;
  supported.
- 0x153B (c173ed5): records that end on the auto time-out are the newest words, the time-out no longer cuts a triggered
  record; benched 2026-10-20 20:40-20:49, recommended until 2026-10-22, now supported.
- 0x153C (bd24bdf; merges da4dc6e, f629cec, 50cbc71, 6229ac3): trigger types with hold-off, peak detect, the hardware
  counter with min / max, the stock design's unused registers removed; benched 2026-10-21 on fw 0.2.104; supported.
- 0x153D (e3a23c2; merges 63872af, f83f80f): the streaming logger and the fractional square generator in place of the
  DDS, the ADC encodes as on 0x153C; the pulse pattern generator was cut (it did not fit), and a first build with
  full-rate encodes was replaced after the 2026-10-22 A/B; flashed 2026-10-22 17:01, accepted by the owner 18:56,
  benched good; supported (the firmware 0.3.0 refuses it).
- 0x153E (source 754e39b, roll da645d0, merge 0cd4768): the 0x153D design with the ADC encodes driven from the PLL outputs through the pin (IOB)
  registers, so every build has the same encode timing; no other logic change; benched 2026-11-06, recommended until
  2026-11-07, now supported; never released, no released firmware runs it. The encode-phase experiments around it
  (-250 / +250 ps images, bench 2026-11-04) are parked.
- 0x153F (roll ea38475, merge 7f4ed8e, dist abd988a): the core-order fix, 0x153E with both ADC cores of a chip captured
  at one instant, so with Filter Off the samples are in the right order at every rate (0x153A to 0x153E took each core
  against its own encode edge and stored core B one conversion late at most rates on the unit); one capture stage per
  chip. Benched 2026-11-07: the designed core delay at twelve rates on both channels, the counter 1000.00 Hz at 20 kSa/s
  Filter Off, battery 201 passed, 0 failed, 1 skipped; CH2 sweep peak at 200 MSa/s, 80 minutes after power-on, A 5.8 %,
  B 1.0 %, a little above 0x153E's A 5.2 %, B 0.65 %, accepted by the owner for the right core order; the release's
  bitstream, recommended.
- Released images committed under `fpga/al3/dist` with `manifest.json`, `BITSTREAMS.md` and the CI check
  `tools/bitstreams.py` (375adb7); releases attach every image that is not withdrawn.

### MCP server and host tools (`mcp/`)

- Protocol client, serial and TCP transport, a device simulator and a FastMCP server (0d8b40f, 8c80c1e, a60d35a): 41
  tools with safety tiers (39 by default; raw FPGA and FEL only when enabled), confirmation tokens for the generator
  and the calibration pin, an audit log.
- Measurement tools: averaged capture, FFT, decay fit, measurements, segmented capture and hardware averaging (4699593),
  the scope's spectrum (7f364a8), host and device Bode sweeps (f0940ee, 363f676, d3a16bb, 0a8e94d), reports as PNG and
  HTML (1a3c0aa), the volts model with the scope's per-core calibration (62da1e0, 5f6bc0d).
- Host data tools: `scope_decode` (UART, SPI, I2C), `scope_mask_test`, `scope_export_csv`, `scope_dvm` (64f23f4,
  19d6eea, 14503d6).
- The 0x153C and 0x153D generations on the host: trigger types, peak detect and `scope_counter` (merge bcb269b;
  7360b62, 717ca16, 6fbd0ff), the counter's auto thresholds (f7fa203); the square generator, Bode on the 5 ns period
  grid, `scope_log` / `scope_log_status` / `scope_log_stop` and `scope_sweep` (3fea867, 1c5715f, 2f940e9); the
  retired registers and READ_LIVE gone (1777a67, eea44e1); two calibration classes and `capture_training` (a8cf41c).
- Diagnostics readers (`scope_health`, `scope_sd_info`, `scope_save_report`, b830434, 8614032) and `scope_cal_probe`
  (516b76a, b3b9c51).
- `fnirsi1013d-flash` (FEL load, persist after a backup, restore; 136eb1b, 9e79583) and its refusal texts for the card
  rule (a7c5727); `fnirsi1013d-sd`, `fnirsi1013d-bench`, `fnirsi1013d-soak`, `fnirsi1013d-bode`.
- `fnirsi1013d-battery`, the hardware battery: the MCP server over stdio as an agent runs it, every step judged, in
  named groups, also on the simulator; a release step (merge 3f659ce; ef59c5e, ce557ee).
- The host findings of the 2026-11-06 battery (2922bf9, merge 3f659ce): the capture's time step and the FFT and DVM
  checked against the divider the FPGA holds; no frequency from a trace without a real swing, a whole period and
  regular crossings (`frequency_reason`); `scope_sweep` without a poll per step; the loopback self-test's level from the
  measured swing; `scope_counter` skips the first gate after a configuration.
- Works installed from the wheel with data under `~/.fnirsi1013d` (8ea8886), tested by the CI `wheel` job (0e1d36b);
  frees the serial port after 30 s idle (275e273).
- Agent measurement guide and the Claude Code skill `fnirsi-scope` (dc7f4b1).

### Documentation and tooling

- Documentation site from `docs/` with MkDocs Material, published to GitHub Pages (9704316, 41d0e2d): install, first
  run, calibration, the screens, the generator, the agent guide, six engineering articles, screenshots taken on the unit
  by `tools/screenshots.py` (d20d753).
- CI and release workflows (573f9b6), release notes from `docs/release-notes/`, bitstream assets and `-rcN` dry runs
  (bd16d02); SD packages built on the user's machine from Atlan4's download (7659ed6); `make_sd_image.py` enforces the
  partition start (1563daf).
- README for the hobbyist visitor, the agent install runbook and the Claude Code skill `fnirsi-install`, a Prepare and
  back up page (50827b1, 3b15377, 2063e88; merges 28fde67, ac4c6a5, 42bf65b, a075dbf); the docs for one firmware
  with one bitstream, 0x153E as the release's (003924d, 991b2da; eda30b2), then 0x153F.
- SPI flash tools for the FT2232D (71774ff, 108df11, fee75d9); protocol specification, hardware preparation guide and
  roadmap (9d32933, 1bd4179, a947e78).

### Development history

#### Firmware (scope application, `firmware/scope`, base Atlan4 v1.00o5)

Up to 0.2.46 a `PC_PROTOCOL=0` build was byte-identical to Atlan4's v1.00o5 image (`make check-reference`,
CI logs up to 2026-10-18). The owner dropped that rule; 0.2.47 removed the switch and the check.

##### 0.2.105 - 2026-10-21 (protocol 1.28, rows 67 and 68): built for FPGA 0x153D

One firmware for bitstream 0x153D (`PC_FW_FPGA_VERSION` 0x153D; any other word shows the mismatch notice): the streaming
logger, the generator as a fractional square, roll mode on the logger stream, three small fixes and what 0x153C dropped.
Merged from fw-d4, fw-d5, fw-nopat, fw-roll, fw-small and fw-cruft on 2026-10-21 and numbered by fw-105 (387ef1e). The
owner cut 0x153D's pattern generator on 2026-10-21 because it did not fit the FPGA, so SET_PATTERN, SET_PATTERN_TRIGGER
and trigger source 3 never shipped. Not benched: the bench list is `firmware/AGENTS.md` section 80; the handoffs are
sections 74 to 79.

**The streaming logger (fw-d4).**

- **Streaming logger** (contract `docs/plans/fpga-0x153c.md` item D4, section 6): LOG_START 0x0214 / LOG_READ 0x0215 /
  LOG_STOP 0x0216 log CH1 and / or CH2 as raw 8-bit samples, the filtered word's high byte, filtered 16-bit or peak
  pairs, for a duration or until stopped, at the contract's rates: 500 kS/s 1 ch 8-bit, 250 kS/s 1 ch 16-bit / peak or
  2 ch 8-bit, 125 kS/s 2 ch 16-bit (sample rate x bytes x channels <= 500 kB/s; higher is E_BAD_ARG detail 1). The scope
  drains the FPGA ring (0x69 / 0x6A / 0x38) into an 8 MiB DDR ring (the NOLOAD `.logring` section, 16.8 s at 500 kB/s)
  and serves chunks of whole words with a sequence number, the FPGA word counter, the gap / ended flags. A lap of the
  FPGA ring or a full DDR ring is a gap (flag, counter jump), and the log continues. GET_STATUS acq_state 5 while
  logging; every other acquisition command answers E_STATE detail 9; the Scope view shows "Logging to the host: 12 s,
  6.0 MB" in its notice slot. Caps bit 23 LOGGER, features bit 11. (2101a2c, ff3a1cb)
- Host tests: `test_log` (the DDR ring and its segments, the drain against the model's 0x153D stream for every format and
  channel mask, the lap and DDR-full gaps, the duration, the tail after a stop, and the drain cost at the contract's
  rates: 500 kB/s through, CPU duty 52-60 % best case, 78-82 % worst case), `test_session` test_logger; eleven 1.27
  logger vectors (151 total). (46d1bb6)

**The generator as a fractional square (fw-d5, fw-nopat).**

- **The generator is a fractional two-step square on the 200 MHz clock** (5 ns edges, every edge within one clock of ideal,
  the mean frequency exact to 2^-16 of a clock per period); a frequency or duty change while it runs is glitch-free and
  taken at once (the step in progress completes). The DDS writes (0x51 / 0x52) are gone. The menu, the calibration
  wizard (its static levels and 1 kHz), the boot state and the Frequency response engine use it.
- SET_GEN: the raw modes are the period P16 and the high time H16 in 1/65536 of a 5 ns clock; GEN is 40 bytes with the
  square's status (running, the pending bit a host chirp paces on, the step, mode active), P16 and H16. GET_INFO's
  generator clock is 200 MHz; caps bit 1 is renamed GENERATOR. Caps bits 24 / 27 and features bits 12 / 13 and the
  command codes 0x0217 / 0x021A are reserved.
- Frequency response: the stimulus period is P clocks of 5 ns (P = 4 M of the DDS era), the frequency grid four times
  finer; READ_BODE's row field 0 is P; `docs/bode-plan-vectors.json` version 2. Commits 30fe638, 4743591
  (Bode on P), 4f12433, 5e5545f (fw-d5); c7a05e3, 78fc734, 990922e (fw-nopat).

**Roll mode on the logger stream (fw-roll).**

- **Roll mode shows real samples again, both channels, continuously** (100 ms/div to 50 s/div): every point is the
  average of the samples of its screen column, taken from the FPGA's streaming logger (200 S/s per channel at 2 s/div and
  slower, up to 4 kS/s at 100 ms/div). The trace scrolls with the newest point at the right edge, without the old
  per-point wait. On 0x153C the roll trace was not valid: it read the live ADC registers 0x24 / 0x26, which that
  bitstream removed. (8e1458d, 827506f)
- **The roll trigger is kept** (Auto rolls at once; Normal and Single wait for the trigger channel to cross the level,
  then take 3000 points; Single then stops). The level now is the trigger pointer's level at every V/div; before it
  matched the pointer at one setting only. EXT is not available in roll mode: it rolls as Auto and says so. (827506f)
- **A capture or a log from the PC takes precedence over roll mode**, as over the normal acquisition: ARM and LOG_START
  stop the roll (STOP) instead of answering E_STATE "UI long time base"; READ_RAW refuses only while the roll runs.
  (532f8af)
- `host_tests/check_retired_regs.py` also fails on reads 0x24..0x27, including a command byte kept in the channel
  settings. (7ca8d78)

**Small fixes (fw-small).**

- **The auto-mode deadline stops the capture at the deadline**: the forced stop (the host's and the Scope view's
  auto-mode deadline, FORCE, the Frequency response and Average deadlines) writes 0x0E = 0 before 0x1A = 0. With an
  explicit SET_TRIGGER `auto_timeout` it wrote 0x1A = 0 alone, the FPGA's own count (0x0E) had not expired, and the
  record ended up to twice the deadline later; a trigger in between was reported untriggered. Host test
  `test_fpga_bus` test_force_deadline. (53551d4)
- **Vmax / Vmin / Vpp with Sample = Peak read the peaks**: the cards take the lowest min byte and the highest max byte of
  the peak record, as the bars draw them (Vp too); a narrow spike showed at about half its height (the midpoint trace).
  Vavg, Vrms, the centre the 50 % trigger level takes, Freq, Period, the widths and the duties stay on the midpoint
  trace. Host test
  `test_peak_bars` test_extremes. (7c3ced0)
- **Calibration**: "ADC readout fault near code 128" now says "power-cycle and retry; report it if it persists" instead
  of "check the FPGA bitstream" (there is one bitstream to run); `docs/guide/calibration.md` explains the message again.
  (cee3268)

**What the 0x153C bitstream dropped (fw-cruft).**

- **No more 0x0F writes**: the UI and host arms and the done poll wrote 0x0F (`sample_read_enable`, a no-op mux on
  every Atlan4 bitstream, removed in 0x153C); gone with `fpga_set_long_timebase` and `scopesettings.samplemode`.
  `host_tests/check_retired_regs.py` (in `make test`) fails on a literal 0x0F / 0x3C / 0x41 FPGA write. (43e2b0a)
- **READ_LIVE (0x0206) and caps bit 9 LIVE_READ retired** (never built): the code still answers E_UNSUPPORTED, the
  bit is reserved; `req_read_live` left the vectors. (b10bc96)
- **0x53 carries K alone**: the core-order swap (SET_DECIM flags bit 0) did nothing on 0x153C and made GET_DECIM's
  status disagree with the FPGA's 0x29; SET_DECIM accepts flags bits 0..2 and drops them, GET_DECIM reports them 0.
  (19618eb)

**One bitstream (fw-105).**

- No checks for a bitstream without the 0x153D features: LOG_START no longer answers E_FPGA detail 1 and roll mode no
  longer stops with "Roll mode needs FPGA bitstream 0x153D" (another bitstream is a mismatch and refused before); a
  stream that stops while logging still ends the log with an error (5c0ea67). The calibration wizard's "Gain calibration
  needs the open FPGA bitstream" screen and the Frequency response's "needs FPGA 0x1534 or later" are gone: the
  generator is always there (fb3a28a).

**Leftovers (fw-left).**

- FORCE (PC_DEBUG bench builds only) on an armed sequencer run answers E_STATE detail 0 "sequencer run: STOP ends it":
  its 0x0E = 0 stayed for the run's later segments and ended each after about two words; STOP ends a run (710f9a3).
- The remaining tests of features that are always present on 0x153D are gone, with no change in behaviour: the
  Frequency response's FIR capability, the filter capability level in the acquisition code, the generator / EXT /
  Filter menu tests, SET_DECIM's peak detect capability, and the wizard's never-returned "no generator" result
  (4865cd1, 9c56216, 0c0bf4c, a3d861a, 4b0475d).

**The mismatch notice after Diagnostics (fw-diag).**

- **The FPGA mismatch notice answers its buttons after Diagnostics**: Diagnostics builds its pages into the hit areas the
  notice uses, and Back put the notice's picture back without its page, so every later tap was tested against the
  Diagnostics Status page, where the centres of Diagnostics, Settings and USB drive hit nothing: the screen looked hung
  (owner, 0.2.104 on 0x153B, 2026-10-21). The notice is built again on the first pass after Diagnostics. The calibration
  class probe no longer runs under the notice (it could arm conversions with an unbounded ready wait on the mismatched
  bitstream). (f08b5b1)

**Gated encodes at Filter Off again: two calibration classes, the counter at full rate only (fw-gated).**

- **Two calibration clock classes, as up to 0.2.104** (owner, 2026-10-22, after the 11:36 A/B: 0x153D's full-rate
  encodes brought 1-2 % CH2 code errors to the slow time bases where 0x153C's gated encodes were clean): the rebuilt
  FPGA 0x153D gates the ADC encodes with the divider at Filter Off again (full rate at 200 MSa/s, with any filter and
  with Peak). The single class of the earlier 0.2.105 builds (fw-fullrate, c8649f4 / 5aafcdb, tried 2026-10-21) is
  reverted: per-class zeros, slopes, noise and gains, the wizard's gated zero point and gain levels, the class checks,
  two noise limits, the class probe, Diagnostics' class rows and GET_CAL's gated fields (73 bit 2, 280..287) are back,
  and a saved block says two classes, so 0.2.104 loads it. (9c7f59d)
- **Calibrations saved by the single-class builds still load**: their gated values are taken from the full rate (core B
  up to about 4 codes and the gain about 1 % off at Filter Off below 200 MSa/s), GET_CAL byte 73 bit 5 says so and
  Diagnostics reads "Calibration lacks the gated rates (a 0.2.105 test build): run Calibrate." until a calibration with
  the gain step replaces them. (9c7f59d) The mcp host reads such sector 708 blocks the same way. (a8cf41c)
- **The counter feeds the cards only at full rate**: with Filter Off below 200 MSa/s the counter sees the divided
  sample stream, so a CH1 / CH2 result counted there is not valid: the Freq, Period, Width and Duty cards show the
  record's measurement, GET_COUNTER clears VALID and sets flags bit 4 GATED (additive, protocol 1.27 unchanged), and
  `scope_counter` says why. With a filter (Hi-Res, Anti-alias), Peak or at 200 MSa/s the cards take the counter.
  (ed6c283, a8cf41c)
- **The encode check still covers every capture**: FPGA read 0x33 predicts the encodes with the divider's enable, so
  the gated captures are checked as the full-rate ones (fpga-d3gate); the data check stays at divider 0. (42f2e6e)
- The host-test FPGA model gates K = 0 at D > 0 again, and 0x05 reads ready after six write clocks on 0x153C / 0x153D.
  (9748de6)

**USB drive: Back in the header (fw-usbback).**

- **USB drive screen: Back at the top right, no Exit button** (owner, 2026-10-22): the screen has the Settings and
  Diagnostics header (title left, Back at the top right, the grey rule) and its Exit button at the lower right is gone.
  Back does what Exit did: "Not allowed!" while the PC still holds the drive, else the card leaves the PC, the USB
  serial port (MCP) comes back and the menu or the FPGA mismatch notice returns. The screen's last line reads "Eject the
  drive on the PC before tapping Back." (c2694f3) The mcp host's E_BUSY "USB drive mode" hint names Back (Exit on
  firmware before 0.2.105).

**ACQ sample rate in STOP (fw-stoprate).**

- **The Sample Rate grid takes taps in STOP** (owner, 2026-10-22; was grey, 1.00o5's rule): the tapped rate is the
  setting for the next RUN, as on bench scopes. It shows green in the grid and in the top bar's ACQ chip; the record on
  screen keeps the rate it was captured at (trace, record slider, cursors, measurements and the stopped zoom), and
  nothing reaches the FPGA until RUN, which arms at the new rate as a tap while running does (the time/div snaps with
  "Time/div set to ... for this rate" when the rate cannot show it). While a rate is pending, the white time/divs are
  those the record can show and the new rate keeps. The host's SET_TIMEBASE, AUTO SET or a time/div that moves the rate
  replace a pending rate; GET_TIMEBASE reports the rate the FPGA holds. In roll the grid takes no tap (it was grey but
  took taps while running). (c4025cf)

**UI tweaks from the 0x153C bench (fw-acqui).**

- **Trigger menu: larger - and + keys**: the Width / N / Idle keys draw their glyphs in the 24 px font, about twice the
  16 px ones (owner, 2026-10-21); the keys and their hit areas are unchanged. (06a7d24)
- **ACQ menu: five-column grids**: Sample Rate and Time per Division in five columns of 74 x 25 px cells (were four of
  68 x 20), so the grids and the row of Roll / Average / Filter / Sample boxes span the same width; texts centred. The
  menu keeps its size. (43e513a)
- **ACQ Filter: Off, Hi-Res, Anti-alias** (owner decisions 2026-10-21): a tap steps Off -> Hi-Res (boxcar) ->
  Anti-alias (CIC3 + FIR) -> Off. A mode the host set over SET_DECIM (CIC2, CIC3, boxcar+FIR, CIC2+FIR), or a saved
  setting from an older firmware, shows by its own name; a tap goes to Off. SET_DECIM and the MCP filter names are
  unchanged. The Spectrum's warning reads "Aliasing possible: set Acquisition > Filter Anti-alias". (e5ad32d)
- **Filter defaults** (owner, 2026-10-21): Scope Hi-Res (was CIC2), Spectrum Anti-alias (was CIC2+FIR), for new settings
  and the DEFAULT button. (178af30) Saved settings that still hold the old defaults (Scope word 207 CIC2, Spectrum word
  212 CIC2+FIR) move to the new defaults on load, so an existing unit's box shows one of the three modes too; any other
  saved mode loads as it is and shows by name (`ui_filter_migrate`).
- **Capture stages: no power-on tie-break, a stronger training, a runtime guard** (fw-capstage, firmware/AGENTS.md
  section 87; bench 2026-10-22 on 0x153D: the quiet training found CH1 A 2..5 clean and kept the power-on 4, which
  garbled a real signal and made the counter read 2 kHz on 1 kHz). Of two equal centres the training now measures both
  again (16 captures each at codes 126..130) and takes the one that stays clean, the lower when both do; the band runs
  every 2 codes with 4 captures (about 1.2 s more for the wizard). The trained clean stages are stored after the
  stored value (sector 708 bytes 504..511). A core flagged 3 times in a minute moves once per boot to another stage of
  its trained set, at once and stored; event 23 a bit 5, GET_HEALTH 106 bit 6, Diagnostics "(trained, a flagged core
  moved)". (76fbaa2)
- **The capture-stage guard leaves a 0x63 written from outside alone** (fw-guardfix, firmware/AGENTS.md section 90;
  bench 2026-10-22: the capture-window sweep wrote 0x63 through DEBUG_FPGA, CH1 A at stage 4 garbled, and the guard
  moved a core from the firmware's value and stored it in sector 708). The self-check reads the 0x63 value the FPGA
  holds with the counts; a capture taken at a value the firmware did not write still shows its counts in GET_HEALTH
  but counts toward neither the guard nor REPEAT, and nothing is logged or stored. (bfbb7ed)
- **The capture-stage training scores the data, not only the 0x36 counters** (fw-capmetric, firmware/AGENTS.md section
  92, fpga/al3/README.md section 18; protocol 1.28, row 68). The 2026-10-22 sweep found capture errors that mix two
  neighbouring codes at a carry, a few codes off, which the 32-code counters pass (CH1 A5, CH2 A4 on the owner's unit).
  The band now parks the quiet input at the carries 63.5, 71.5, .. 191.5 with 2 captures per stage, reads 2048 words of
  each core per capture and keeps only the stages whose 3-sample-median residual is within 25 % (+ 1/4 code^2) of the
  core's best outlier-free stage; the pick, the tie pass and the stored set work on that quiet set. GET_CAL is 432
  bytes: 364..431 the channel's last training (quiet sets, residuals, outlier sums); mcp `scope_calibration_info`
  `capture_training`. (b9eae5a, 8921016, 2f11674)
- **The capture-stage training scores its own capture** (fw-capmetric2, firmware/AGENTS.md section 92; bench
  2026-10-22 17:20: the residuals were flat over the stages and the A cores 160x the B cores). The training captures
  stopped after the wizard's 1000-word auto time-out, so the 2048 words read from the record's middle were stale ring
  contents and the outlier counts covered 1000 words; the time-out is now the record's 8000 words. A trained core whose
  best stage is noisier than a quiet input can be (over 128 / 16 code^2 per sample, about 3.2 codes rms) now fails the
  training: "Capture stages: data too noisy for ..." with the readout fault line, nothing stored. (4ba6cf5, a0e0156)

**Counter thresholds follow the signal (fw-ctrauto).**

- **The hardware counter's level and hysteresis are auto** (bench 2026-10-22 on 0x153D: CH1 on an RC node at 1 kHz,
  89..184 codes with slow settles, read 2.6 to 13.7 kHz at the fixed hysteresis 6 and 1 kHz at 16 and 32): after each
  gate the firmware centres the band on the gate's raw min / max midpoint with hysteresis round(span / 6), at least 6
  codes and at most half the span (16 on that node). A gate counted at thresholds more than max(2, h / 4) codes off what
  its min / max ask for (a new signal or range, the first gate after boot) is not VALID and does not reach the cards
  (they show the record's value for it); the pass then writes the new thresholds and restarts the gate. Within that
  deadband nothing is written, so noise does not restart the gate. A span under 12 codes keeps the thresholds and is
  not used. The counter no longer follows the trigger marker. GET_COUNTER: level 0 and hysteresis 0 mean auto (level 0
  followed the trigger level before; the wire layout and protocol 1.27 are unchanged), a non-zero value pins that one;
  vector `req_get_counter_auto` replaces `req_get_counter_follow_trigger`. (241e4d1, 540e75b) The mcp host matches:
  `scope_counter(level='auto', hysteresis='auto')` (level 'trigger' is gone), `level_auto` / `hysteresis_auto`, a
  misfit first gate skipped, caveats for a signal under the auto span or outside pinned thresholds (from fw-hyst), the
  simulator's auto rule and its low threshold saturating at code 0. (f7fa203)

**Quiet relays: the Frequency response view and host requests (fw-relay).**

- **A host acquisition request or RUN closes the Frequency response view first** (bench soak 2026-10-22 on 0x153D: a
  device sweep had left the view open, so every SET_ACQ_STATE RUN started a RUN sweep whose planned ranges switched the
  relays, a click every 10 s cycle; owner decision): SET_CHANNEL, SET_TIMEBASE, SET_TRIGGER, SET_TRIGGER2, SET_DECIM,
  SET_SEQ, SET_GEN, ARM, LOG_START, CAL_PROBE and SET_ACQ_STATE RUN leave the view as Menu > Scope does (the settings
  from before it come back, then the request applies; a sweep in progress ends as stopped, reason 6, no longer reason
  5). No host request but BODE_CTRL starts a Bode sweep; STOP, BODE_CTRL, READ_BODE and the reads keep the view. Wire
  layout and protocol 1.27 unchanged (row 60 updated). The simulator matches (`P.BODE_LEAVE_CMDS`); the mcp caveats
  and guides say the view closes at the next host setting or capture. (7b797bd)
- **The front-end relays are written only when their value changes**: `fpga_relay_write` keeps what the FPGA holds for
  0x33 / 0x34 / 0x36 / 0x37 (any write, including DEBUG_FPGA, updates it; a range above 5 is ignored as by the FPGA),
  and every range / coupling write (RUN, menu close, settings load, Diagnostics, the wizard, host SET_CHANNEL) goes
  through it. A rewrite of the same value never switched a relay (the FPGA latches the byte); this removes the bus
  rounds and makes the relay writes countable (fpga_model, mock HAL). (4ca4ea0)

**The capture self-check no longer flags Filter Off captures at divided rates (fw-capgate).**

- **The outlier counters are read only after captures taken with the ADCs at full rate** (bench 2026-11-06, the MCP
  battery on 0x153E: a 1 kHz square captured with Filter Off at 200 kSa/s and 2 MSa/s was flagged, the runtime guard
  moved CH2 B and then CH1 A off the stages the wizard had trained and stored that on the card, and with REPEAT set
  every Frequency response sweep ended with reason 8, "ADC readout fault"). The check compares the two cores of a
  chip, which see a signal alike only 5 ns apart; with the encodes gated they sample half a record sample apart and a
  real edge counts on one core alone. Since the encode check covers every capture (0.2.105, fw-gated) the self-check
  was reached after every capture; `fpga_capture_check` now returns unless the FPGA holds divider 0, a filter or peak
  detect. A unit that was moved needs one calibration (it trains the stages again and clears REPEAT). Wire unchanged.
  Host test `test_gated_capture_is_not_checked`; firmware/AGENTS.md section 96.

**Bad stored settings no longer leave the scope unusable (fw-settings0).**

- **A stored settings record is checked whole before it is applied** (bench 2026-11-04: the card's record had a valid
  checksum but zero PWM centres, generator and memory depth, so nothing recorded, time/div did not change and the
  calibration did not bind). The power-off interrupt had saved it during an earlier boot, before the settings were fully
  loaded. Now nothing is saved before the boot has applied the settings, and a record is applied only when its version,
  checksum and every field's range pass (the UI's and the SET_* commands' limits). A record that fails loads the
  defaults with the calibration's own PWM centres (so a stored calibration still applies), says so ("Saved settings not
  valid: defaults loaded" in the Scope view, the first-run screen, Diagnostics "Settings sector invalid"), and is left on
  the card until a setting changes. Wire unchanged (GET_HEALTH byte 32 bit 3 now also means "fields in range").
  firmware/AGENTS.md section 94. (edeca27, b6c6b72)

**Built for FPGA 0x153E (fw-153e).**

- **FPGA bitstream 0x153E: the ADC encodes come from the PLL through the pin registers, so every build has the same
  encode timing; the firmware runs with 0x153E only and asks for a calibration after the flash.** `PC_FW_FPGA_VERSION`
  0x153E (registers, commands and behaviour as 0x153D; protocol 1.28 unchanged); a scope still on 0x153D shows the
  mismatch notice (1fb783b). A calibration saved on 0x153D loads, but the capture stages run at the power-on value until
  the wizard trains them again; the first-run screen opens at boot with "Calibrated on FPGA bitstream 0x153d: calibrate
  again for 0x153e." until the wizard's Save (9bd7cce). mcp: the simulator and the mismatch text on 0x153E (82c04f0).
- SET_TRIGGER2's refusals of runt / window / range / both cores / level2 now say "not in this bitstream" instead of
  naming 0x153E, the word the planning documents had given those features (ceda9a0). `tools/bitstreams.py check
  --release` requires the recommended bitstream to be the firmware's `PC_FW_FPGA_VERSION` (23266f0).

**Built for FPGA 0x153F (fw-153f).**

- **FPGA bitstream 0x153F: both ADC cores of a channel are sampled at the same instant, so Filter Off records hold
  the samples in the right order at every sample rate; the firmware runs with 0x153F only and asks for a calibration
  after the flash** (bench 2026-11-06 on 0x153E: core B one conversion late at most dividers, the trace zigzagging on
  every edge, a 1 kHz square counted as 2 kHz at 20 kSa/s). `PC_FW_FPGA_VERSION` 0x153F (protocol 1.28 unchanged); a
  scope still on 0x153E shows the mismatch notice; a calibration saved on 0x153E asks "Calibrated on FPGA bitstream
  0x153e: calibrate again for 0x153f." (c3099d5).
- **The capture-stage training picks one stage per chip**: 0x153F has one capture instant per chip (0x63 bits 2:0 /
  8:6; the B fields and the reference bits select nothing; power-on 0x06DB). The wizard still scores both cores and
  takes a stage that is quiet on both; the tie pass and the runtime guard act per chip, the B reference pass is gone, and
  a chip with no stage quiet on both cores fails the calibration with the cores named. Diagnostics and GET_CAL show
  "CH1 A3 B3" (the B field is written equal to the A field). Stored format and wire layouts unchanged (b935a88). mcp:
  the built-for word, the power-on value, no " A-clk" (7cf2029). protocol.md 5.1, 7.3, rows 64 / 68 and three host
  vectors (0684ef1). Not benched; `tools/bitstreams.py check --release` fails until the bench marks 0x153F recommended.
- **EXT trigger at 100, 66.7 and 50 MSa/s (dividers 1..3) with Filter Off**: the shift that puts the EXT edge at the
  trigger point is 12 samples there (was 14), as at 200 MSa/s; 0x153F takes core A one word earlier at those rates
  (fpga-153f's contract). Model numbers, not benched. mcp `ext_shift_legacy` follows.

##### FPGA bitstream 0x153D - 2026-10-21 (fpga-d3; fpga/al3/dist, built, simulated, not flashed)

- The 0x153D bitstream (`fpga/al3/dist/al3-0x153D.bin`, sha256 `0e2cdbce...150e`, flash image `04e3328b...d0e7`, status
  unbenched, min firmware 0.2.105 as a placeholder: the coordinator numbers the firmware built for it): the streaming
  logger (fpga-d1, 0x69 / 0x6A / read 0x38, README section 16) and an accurate fractional square generator in place of
  Atlan4's DDS (0x6C entries 0 / 1, 0x6D, read 0x39; 0x51 / 0x52 retired; every edge within one 5 ns clock of ideal, the
  mean period exact, glitch-free changes on the run; section 17). The pulse pattern generator with bursts, marker trigger
  source and its own trigger engine of the fpga-d2 branch was **cut by the owner at integration** (2026-10-21 15:55): the
  full design filled 96 % of the logic cells and did not close timing; the square keeps 13.8 % of the LEs free
  (6430 LUT / 7451 LE). Timing closed at 4.945 ns on clk_200MHz after 21 placement rolls (ecdc6f0: two clk_200MHz always
  blocks moved, no logic change). Contract transcript `tb/contract_0x153D.txt` with fw-d4's logger and fw-d5's SET_GEN
  sequences; tb_square (14102 checks) and the full `tb/run.sh` (18 steps) on both seeds. Not flashed: the owner flashes
  from dist per `fpga/al3/AGENTS.md` "0x153D D3 integration".
- 0x153D now encodes the ADCs at full rate at every setting (owner 2026-10-21 17:59; 646c453): with K = 0 the write path
  keeps one captured pair per D + 1 write clock edges, so the hardware counter, the outlier counters and the encode
  self-check see the full-rate stream at every timebase and the 0x05 ready wait is 60 ns at every rate; the logger's W
  reads 0 after 0x01 = 1 again (9ba3ddf, the fault the short ready wait exposed; fpga-d3c's register audit found no
  other); timing re-rolled (50b4abe: clk_200MHz 4.955 ns, 6385 LUT / 7420 LE, 85.9 %), testbenches and the contract
  transcript updated (25457ff); README section 17 "Full-rate encodes and sample skipping".
- 0x153D encodes the ADCs as 0x153C again (owner 2026-10-22 after the 11:36 A/B: the full-rate encodes gave CH2 1-3 %
  code errors from the AD9288's partner-core coupling at every timebase, 0x153C reads 0 % at 2 MSa/s): gated by the divider
  with the filter off, full rate with a filter, peak detect and at 200 MSa/s; logger, square, version and the W fix kept
  (ebf3645 reverts 646c453 and its testbench changes); roll h1 (e3a23c2) closes every clock at 4.983 ns with the encode
  pads on 0x153C's; `dist/al3-0x153D.bin` `fd0be7a2...e96a` (padded `aa252fb7...63cc`), unbenched; README section 17.

##### FPGA bitstream 0x153C - 2026-10-21 (fpga-c4; fpga/al3/dist, built, simulated, not flashed)

- The 0x153C bitstream (`fpga/al3/dist/al3-0x153C.bin`, sha256 `2580b090...c7f2`, status unbenched, min firmware 0.2.104):
  the trigger types (pulse width, Nth edge, timeout on CH1 / CH2 / EXT) and the trigger hold-off (fpga-c1, README section
  12), peak-detect acquisition (fpga-c2, section 14), the hardware counter with min / max (fpga-c3, section 13), and the
  cruft removal of the one-bitstream rule (write 0x3C / read 0x41, reads 0x24..0x27, write 0x0F, 0x53 bits 4..2; the
  sample-rate divider taken on 20 bits; -206 LUT against the merged source; 78ccaa0). Timing closed at 4.772 ns on
  clk_200MHz with the post-pass lane adders in one stage and the hold-off block placed (1f1ded4; bd24bdf removes a div20
  alias wire that only changed iverilog's ordering of a same-timestep race, same bytes); contract transcript
  `tb/contract_0x153C.txt` with the firmware's 0.2.104 sequences (ddb10ed); README section 15 has the build, the tests and
  the bench checks. Not flashed: the owner flashes from dist per `fpga/al3/AGENTS.md` "0x153C built, fpga-c4".

##### 0.2.104 - 2026-10-21 (protocol 1.26, row 66): built for FPGA 0x153C

One firmware for bitstream 0x153C: trigger types (pulse width, Nth edge, timeout) with hold-off, peak detect, the
hardware counter, and the two device rows (Type in the trigger menu, Sample in ACQ). Merged from fw-c5, fw-c6, fw-c7,
ui-type and ui-sample on 2026-10-21; numbered at the merge.

**The ACQ Sample row and the peak bars (ui-sample).**

- **ACQ Sample row** (`docs/plans/ui-rows.md` section 3; commits 7098449, 4a93304, acc1884, 09dac96): the ACQ menu is 478 px
  wide with the Memory column moved right by 98 px and **Sample** ("Normal" / "Peak") as the fourth box of the Roll /
  Average / Filter row. Peak runs peak detect (SET_DECIM filter 4's path) in the Scope view, greys the Filter and Average
  boxes with their values kept and says "Peak:" / "Filter and" / "Average" / "not applied" in the Memory column; the depths
  above 6000 go as with a filter; Normal brings the Filter back. Grey in roll mode ("Not in" / "roll mode"), no box in the
  Spectrum analyser. Saved in settings word 211 bit 3; Restore default settings sets Normal.
- **Peak records on screen**: one vertical bar per column from the lowest min to the highest max (integer column walk,
  `peak_bars.c`), red when either byte is at 0 or 255; phosphor accumulates the bars; X-Y and the cards use the midpoints.
  Trace style greys while Peak; its value "Peak" is renamed **"Bars"**.

**Peak detect (fw-c6).**

- **Peak detect** on FPGA 0x153C (`docs/plans/fpga-0x153c.md` section 4, item C6): **SET_DECIM filter 4** sets Sample Peak
  (the Filter's K / FIR kept behind it for the way back; the FIR flag with it is E_BAD_ARG 1), filter 0..3 sets Normal. The
  record is the 16-bit geometry with each word = { max, min } of the window's raw codes (N = 2 (floor(D / 2) + 1) samples at
  200 MSa/s); the firmware writes 0x53 = 1, 0x54 = 0, 0x56 = 2 and the trigger level as raw << 8. At 200 MSa/s and for
  totals over 8190 the record stays legacy (GET_DECIM why 2 / 3), as with the filter.
- **The bytes**: the mode byte reads 0x81, the shift byte (GET_DECIM 3 / 25 / 27, GET_CAPTURE_INFO 69, READ_TRACE 31) carries
  bit 7 peak active and bit 6 peak written (0xC0), GET_DECIM 0 = 4, GET_CAPTURE_INFO 79 bit 1 = peak and bit 0 = 16-bit
  (now for single captures too); **READ_RAW layout 3** = per channel the minima then the maxima (layout 2 on a peak record
  and layout 3 on any other record are E_BAD_ARG 2); READ_TRACE's 8-bit trace is the corrected midpoint, WIDE the pairs.
  Caps bit 21 PEAK_DETECT, features bit 9. Matches mcp-c8's host vectors byte for byte.
- The two raw bytes go through one 8-bit correction, the mean of the two cores' gains and offsets in the full clock class
  (the ADCs run at full rate under peak detect); a word is overloaded when either byte is 0 or 255; Average is not applied
  while Sample is Peak and SET_SEQ averaging with peak on is E_STATE 7 (GET_SEQ fit 9, ARM E_STATE 3). The ACQ Sample row
  and the Scope view's bars are a separate item (`docs/plans/ui-rows.md` section 3).
- Host tests: `test_fpga_bus` test_peak (the bus model writes { max, min } words of synthetic windows), `test_session`
  test_peak_math / test_peak_protocol, `test_seq`; vectors: three refusals and the `decim_peak` maths section (134 total).

**The hardware counter (fw-c7).**

- **Hardware counter** (FPGA 0x153C, item C7): the firmware configures the counter at boot (0x62 = level 128 / hysteresis 6,
  0x61 = gate 100 ms on the trigger source) and reads its 16-byte snapshot once per screen pass (17 bus strobes, about
  5 us). The **Freq, Period, +Width, -Width, +Duty and -Duty cards** of the trigger channel show the counter's values
  (reciprocal counting over the gate: 5e-7 relative resolution at 100 ms, the crystal's accuracy on top) while it holds
  a current result with at least two edges; the other channel's cards, the voltage cards, EXT and signals under the
  thresholds keep the record's measurement. Same formats as before. The counter's level follows the trigger marker
  (hysteresis 6 codes) unless the host pins it; a time base or filter change restarts the gate so no result mixes two
  rates (`fpga_counter.c`, firmware/README.md "Hardware counter").
- **GET_COUNTER (0x0213)**, cap COUNTER (bit 22), features bit 10: `what` 0 reads the held result, 1 configures (gate 0 /
  10 ms / 100 ms / 1 s, source trigger / CH1 / CH2 / EXT, level with 0 = follow the trigger level, hysteresis) then reads;
  24 bytes: flags (NEW, VALID, EXT, CH2), seq, gate, source, E, T, W, min, max, level, hysteresis, freq_mHz. Answered
  inside menus (no FPGA access in the handler; a configuration is written by the next pass). Byte-exact with the mcp's
  `host_` vectors (mcp-c8).
- Host tests: `test_fpga_bus` test_counter / test_counter_derive on the bus model's synthetic square waves,
  `test_session` test_counter, `test_ui` test_counter_cards; six 1.26 counter vectors (137 total).
**The trigger menu's Type row (ui-type).**

- **Trigger type in the trigger menu** (`docs/plans/ui-rows.md` section 2; FPGA 0x153C): a sixth row "Trigger" / "type"
  with Edge, Pulse, Nth. Under Pulse the edge row reads "Pulse" / "polarity" (Positive / Negative) and two rows follow:
  "Width" (- / + on the 1-2-5 ladder 10ns .. 10s, only the steps the sample rate can count) and "Pulse" Shorter / Longer.
  Under Nth: "N" (1 .. 65535 in its value box, - / + by 1, a tap opens the keypad) and "Idle" (- / +, "Off" below the
  ladder). The menu is 336 px, 430 with the parameter rows; the waveform viewer greys the rows; Frequency response draws
  no parameter rows and keeps "Not used by the sweep" last.
- The Width and Idle times are kept in time across rate changes: words = round(t / Tw) from the trigger stream's word
  period (10 (D + 1) ns legacy, N x 5 ns with the Filter, 5 ns on EXT), clamped to the FPGA's 1 .. 2^24 - 1 (Width at
  least 2); a step the new rate cannot count snaps to the nearest it can, with "Width set to 5us for this rate" / "Idle
  set to 5us for this rate" shown after the time/div's own notice (the notice line queues two, nothing is lost).
- The menu arms through the SET_TRIGGER2 path (`fpga_trig_write`): GET_TRIGGER shows the menu's type, N and H; a host
  SET_TRIGGER2 shows in the menu as the nearest ladder step and keeps its exact words until the rate changes.
- The trigger chip's edge symbol slot shows the type's glyph: the rising / falling edge, one full pulse of its polarity,
  two short edges and one tall. "No trigger: check the level and Width" / "No trigger: check the level and N" / "No
  trigger: check the level, N and Idle" replace the plain hint for those types (the Spectrum's line too).
- Settings words 202 / 203 (the retired 1.00o5 hold-off slots, marker 0xA000) hold the type, polarity bit, Width and
  Idle steps and N; a sector without the marker reads Edge; Restore default settings resets them.
- The Frequency response sweep arms the edge type whatever the menu holds (a qualified type would make every point
  wait for the time-out).
- Host tests: `test_trig_ui` (ladder, word periods, ranges at six rates, snap, steps, registers per type, host round trip,
  settings words, the glyphs as pixels), `test_acq_view` the notice queue, `test_ui` the hints; `test_ui_diag` follows
  the 0x153C built-for word (four 0x153B literals left by fw-c5).

**Trigger types and hold-off (fw-c5).**

- Built for FPGA bitstream **0x153C** (`PC_FW_FPGA_VERSION`; the mismatch text follows the constant): a scope on 0x153B shows
  the notice until fpga-c4's bitstream is flashed. Caps bits 2 HOLDOFF (0x1B is the trigger hold-off in 5 ns units) and
  20 TRIG_TYPES; features word bit 8.
- **SET_TRIGGER2 (0x0219)**: the trigger definition in one 24-byte request: type (edge, pulse width shorter / longer than
  N, Nth edge after an idle time of H, timeout of N), polarity, source, N, H, level, hold-off; nothing is converted (N and
  H are samples of the trigger stream, one memory word on CH1 / CH2, 5 ns on EXT). Runt / window / range / both cores
  (0x153E) and out-of-range fields are E_BAD_ARG with the byte offset as detail. **GET_TRIGGER** grows to 52 bytes (12 the
  hold-off, 28..51 the SET_TRIGGER2 body that reproduces the trigger); **SET_TRIGGER**'s hold-off field is accepted (was
  E_UNSUPPORTED); **GET_STATUS** grows to 52 (48..51 FPGA 0x37 / 0x34 read while a host capture is in flight: hold-off
  running, qualifier state, edges still to count); **GET_CAPTURE_INFO** to 112 (96..111 the trigger extension the capture
  was armed with).
- The FPGA side (fpga_bus.c): one copy of the extension, written at SET time with 0x66 = 1 (the next arm clears a running
  hold-off; re-arms between definitions keep it, so a train's pulses are skipped) and re-written inside every sampling
  reset window (UI and host arms alike); boot writes the power-on state once. The UI's Type row, peak detect and the
  counter are separate items.
- Host tests: `test_fpga_bus` test_trig_ext (every type's arm sequence, the 0x66 one-shot, the hold-off across re-arms on
  the bus model), `test_session` test_trigger2; nine 1.26 vectors in `docs/protocol-vectors.json` (115 total).

##### 0.2.103 - 2026-10-21 (protocol 1.25, row 65)

- One supported FPGA bitstream (owner 2026-10-20 21:52): the firmware runs on `PC_FW_FPGA_VERSION` (0x153B) only; the
  capability word, the geometry and every feature decision come from that constant, the version word is read once at
  boot and compared. A mismatch (older or newer) boots into a full-screen notice ("This firmware needs FPGA bitstream
  0x153B. This scope has 0x1532. Flash it as the guide says, or remove the card to run the stock firmware") with
  Diagnostics, Settings and USB drive reachable; the acquisition, the views and the generator never run. GET_INFO 80
  bytes (76 built-for word, 78 flags bit 0 mismatch), GET_HEALTH 128 (layout 3, 124 / 126 the same), E_UNSUPPORTED
  detail 1 for every command outside the basic set; the Diagnostics FPGA line and the report say it.
- Removed: the stock 0x1432 / Atlan 0x1532 / EF2 / EP4 code (fixed geometry, no generator, `fw_FPGA`), the 0x1532..0x1537
  encode-heal and core-order workarounds, the fw 0.2.97 stop geometry and GET_CAPTURE_INFO flags bit 6 ("may be
  spliced", never set now), the per-bitstream bus contract and every branch on the version word or on a capability bit
  that cannot be false on 0x153B (62 sites in 11 files, 14 files of variant code).
- Average is one behaviour (owner 2026-10-20 21:59): every displayed record is the mean of N records on both paths, N
  from one planner (2..64, a power of two, within the 40 ms budget; the MCU path counts its readout at 0.3 us per bus
  byte). Legacy records that fit the accumulator stay hardware runs; 16-bit and deeper records are armed N times and
  summed by the MCU within the pass (3000 16-bit samples at 1 MSa/s: N 4, about 27 ms; 6000 legacy at 200 MSa/s: N 8;
  10 kSa/s: single records). Atlan's running (trace + previous) / 2 average is gone. GET_STATUS 46: 0 off, 1 the MCU's
  mean, 2 hardware; 47 log2 N.
- FPGA cruft audit (coordinator 23:29, docs/plans/fpga-0x153c.md section 13): 0x53 bits 3 / 4 (dead since 0x153A) are
  written 0 (`PC_DECIM_FLAGS` is the swap bit only; SET_DECIM still accepts flags bits 1 / 2), the commented-out 0x3C
  writer (`fpga_set_battery_level`) is deleted (no 0x41 reader exists), and a raw divider above 2^20 - 1 is E_BAD_ARG
  detail 4 (`PC_DIVIDER_MAX`; the UI table's largest is 399,999 at 500 Sa/s, the Bode planner's 524,287 at 1 Hz; host
  tests assert both).
- Host tests: the tests of the removed paths are gone (test_auto_stop_geometry, test_seq_older_bitstreams, test_contract,
  the per-bitstream halves of test_info / test_enc_check / test_capture_stages / test_decim_*, test_spliced_retake);
  test_info covers the fixed caps and the mismatch on six other words, test_ui_diag the notice screen, test_seq the
  planner for both paths.

##### 0.2.102 - 2026-10-20 (protocol 1.24, unchanged)

- Diagnostics: the Firmware tile's OK case reads just "Running 0.2.102"; "the image the card starts" was clutter (owner
  2026-10-20 19:24).

##### 0.2.101 - 2026-10-20 (protocol 1.24, unchanged; rows 40 and 55 updated)

- SD write window: writes end at the card's FAT32 partition, capped at sector 16384 (8 MiB; was 2048), so the image at
  sector 750 may grow to about 7.6 MiB (f2c53e7). Up to 0.2.100 the window stopped at 2048 whatever the partition said,
  and `fnirsi1013d-flash --persist` refused 0.2.100's own image (1510 sectors, 750..2259) on the owner's card
  partitioned at 8192 (bench 2026-10-20 18:51). SD_INFO's check 3 and the card image identity use the same bound (an
  image ending past 16384) instead of the old 2048-sector length limit. A write past the end now answers "partition
  starts at P: it must start at L or later" or "past sector 16383, the end of the write window". BOOT (16-79) and
  CONFIG (708-710) protection unchanged. Atlan4's bootloader loads the image by its eGON length with no size limit of
  its own (firmware/AGENTS.md section 67).
- Cards for this firmware have their FAT32 partition at sector 16384 (8 MiB) or later; the install guide's "sector 2048
  or later" could not hold the image (f758b51).

##### 0.2.100 - 2026-10-20 (protocol 1.24, unchanged)

- Diagnostics, Restarts tile: only a crash counts (owner 2026-10-20 18:12; 5879193). A deliberate restart (a firmware
  load over FEL, Enter FEL, an update, a self-restart: exception type 0) is normal and reads OK "No crashes." with the
  time up. Check: an earlier run crashed ("Crashed once before this run: data abort." "If it happens again, save a
  report."). Fault: this run follows a crash since power-on ("Crashed 2 times this run: data abort at 0x...", "Details
  on the Log page."). No exception jargon on the Status page; the Log page and event 15 are unchanged. The tile lines
  wrap to the tile (five 13 px lines).
- Diagnostics, calibration noise: the rows are labelled "Noise RMS, inputs open" and use the calibration's own limits,
  gated 1.0 code and full rate 3.0 codes, on the Status page and the Calibration tab (owner 2026-10-20 18:13;
  5879193). Up to 0.2.99 they were 0.3 / 1.0 code, marked provisional, so a unit that had just passed calibration
  could read Check (the owner's CH2 full rate 2.75 codes). One pair of constants in `adc_cal.h` serves the wizard and
  Diagnostics. Over a limit the advice is "move chargers and the USB cable away and calibrate again. If it stays, the
  input stage is noisy."
- Calibration wizard: the gated noise limit tightened from 3 codes to 1 code RMS, the full-rate one stays 3 codes
  (5879193). The owner's unit reads 0.06..0.50 gated. A noise failure's second line names the limit ("Noise RMS,
  inputs open, limit 1.0 code: move chargers and the USB cable away."); the short reason reads "too much noise: unplug
  the probes, move chargers and USB away".
- mcp: `scope_cal_probe` marks a point `noisy` against its class's limit (`protocol.cal_noise_limit16`); the simulator
  keeps the full-rate limit for every point, since its noise model has one level for both rates.
- Version 0.2.100: the first three-digit patch. Nothing assumed two digits; `build_id.c` now refuses a version longer
  than the 15 characters its field holds (53f37e1).

##### 0.2.99 - 2026-10-20 (protocol 1.24, unchanged; row 60's invalid flag bits gain bit 4)

- Frequency response: points where CH2 is under 3 codes (ch2_small) are grey, in magnitude and phase, and the
  markers and cards (Level, -3dB, Peak, Q, the phase crossings) leave them out like the other flagged points; the
  cursor box says "CH2 small" (owner 2026-10-20 16:22; a590c1f). On the bench a two-pole RC swept to 10 MHz read CH2
  under one code above 500 kHz at 100 mV/div, and the magnitude climbed back from -69 to -34 dB: generator pickup,
  drawn as data until now.
- Frequency response: when such points are on CH2's finest range (100 mV/div), the warning line says where and what
  helps, in two lines: "CH2 too small above 541 kHz to measure: set Stop below it or press AUTO SET." / "Less
  pickup: short ground lead on CH2." On Constant with a finer range left, "CH2 small: decrease V/div in CH2 menu or
  Auto" stays (a590c1f). AUTO SET reads an overview with only such points as no response.
- mcp: `ch2_small` is in `BAD_FLAGS` (left out of the markers, grey in `scope_report`'s plot, whose line now joins
  valid points only), and a sweep with such points on 100 mV/div gets the same sentence as its first caveat
  (`scope_bode_sweep`, `fnirsi1013d-bode`; 41cf0e5).

##### 0.2.98 - 2026-10-20 (protocol 1.24, unchanged)

- Frequency response: 0.2.97 counted about half of the engine's captures as time-outs and retook others as maybe
  spliced (bench: 33..40 captures, 10..22 time-outs, 8..15 other retakes per sweep, 2.4..3.6 s instead of 25, 0, 0,
  1.5 s). The engine's records start with pretrigger 0, where a trigger on the first word reports the same address as
  a time-out, and its short time-out made the cut check fire on every early trigger. The engine reads its records as
  0.2.96 did again, with 0.2.97's contiguous time-out records kept; the UI applies the 0.2.97 rules to its auto mode
  only. Host captures unchanged (d1f4e6b).

##### 0.2.97 - 2026-10-20 (protocol 1.24, unchanged; GET_CAPTURE_INFO flags bit 6)

- Auto-mode records on FPGA 0x1532..0x153A are no longer spliced (fpga/al3/README.md section 11; 49d99bf, 13f88b1,
  cd1df51). Since 0.2.41 the auto mode armed normal and forced the stop at its own deadline, after the ring had wrapped
  many times, while these bitstreams report the time-out record as ring words 0 .. total - 1: whenever the stop
  landed inside the record, its two parts were one ring apart (bench 15 of 32 untriggered host captures, about every
  fifth untriggered Scope-view trace at fast time bases). Now the host's and the UI's auto mode and the Frequency
  response engine arm the FPGA's own auto mode with 0x0E chosen so the FPGA stops where those words are the last
  pass's (at or just after the same deadline), and read a record as triggered only when 0x14 differs from the
  pretrigger (an edge after the stop no longer makes a flat record "triggered"). Calibration / auto setup
  conversions and host segment runs in auto mode get the same 0x0E rule (a segment run with 120 words in 128-word
  slots spliced every untriggered segment). On 0x153B and later the firmware keeps the forced stop, which is safe
  there.
- GET_CAPTURE_INFO flags bit 6: the record may be spliced. Set when the firmware still had to force a stop on
  0x1532..0x153A (its safety net, or a host FORCE), on EF2 / EP4 forced records, and when a trigger came so close to
  the FPGA's time-out that the stop may have cut it. The Frequency response engine takes such a record again. mcp:
  `Capture.maybe_spliced`, a capture caveat and the `.npz` metadata (dc35b9f).

##### FPGA bitstream 0x153B-pre - 2026-10-20 (fpga-gen11; fpga/al3/dist, not flashed)

- Records that end on the auto time-out or on the firmware's forced stop are no longer spliced (fpga/al3/README.md
  "Changes" section 11). Up to 0x153A the FPGA reported the trigger address `pretrigger` on a time-out, so the firmware
  read ring words 0 .. total - 1 while the write pointer had stopped at a random word after the firmware's auto-mode
  force (0x1A = 0 after max(100 ms, two records)): whenever that word fell inside the record, the words after it were
  one ring (8192 words) older than the words before it (bench 2026-10-20 12:32: 15 of 32 untriggered host captures,
  the phase jump equal to 8192 words at every splice; the Scope view's untriggered traces at fast time bases carry the
  same seam). 0x153B reports W - total + pretrigger (W the address after the last word written), so the record read
  from `0x14 - pretrigger` is the newest total words; a trigger before the time-out now completes its post-trigger
  words (the Frequency response engine's records with 0x0E = total were cut at the time-out); no trigger is taken
  after the stop, so 0x18 describes the record. Cycle-identical to 0x153A otherwise. Firmware notes for 0x1532..0x153A
  (the forced stop cannot be made exact there) are in the same README section.

##### 0.2.96 - 2026-10-20 (protocol 1.24, unchanged)

- A host command that changes something now closes Diagnostics (as Back does) before it runs, as it closes a menu
  (e8750f5). Before, Diagnostics stayed open and the command drew the view under it into the Diagnostics screen
  (bench 2026-10-20 15:25: the Spectrum's waterfall and later the Frequency response inside the Diagnostics frame
  in the screenshots). READ_SCREEN, the GET_* reads, READ_BODE and the status requests leave Diagnostics open.

##### 0.2.95 - 2026-10-20 (protocol 1.24, unchanged)

- Frequency response: the Sweep fold-out's CH2 range row reads just "Constant", without the V/div, which the CH2 button
  shows (owner 2026-10-20 14:51).

##### 0.2.94 - 2026-10-20 (protocol 1.24; BODE_CTRL answer 58 bytes)

- Frequency response: the Sweep fold-out's CH2 range reads Auto or Constant, not Hold (owner 2026-10-20 14:16;
  39213e7, 96eb3e5). Constant is the V/div of the CH2 menu, the channel's own setting, which the CH2 button
  shows (the row says just "Constant", owner 14:51). A sweep on Constant writes no other CH2 range, not even in its first capture; a clip or a drop
  only flags the point, and the warning names the CH2 menu. When AUTO SET picks Constant it sets CH2's V/div, so the
  CH2 button shows it; leaving the mode keeps CH2's V/div on Constant.
- Frequency response: choosing a V/div in the CH2 menu while the view shows sets CH2 range Constant, and a sweep in
  progress starts again on it (93a0c0f; the coordinator's addition, the owner to confirm).
- Frequency response: AUTO SET's CH2 rule leaves out points whose record was bad, and BODE_CTRL's answer grows to 58
  bytes with the latest AUTO SET's CH2 verdict, its reason, the points it counted and the spread (96eb3e5, 70e9a9b;
  mcp `BodeCtrlResp.auto_ch2_*`, docs/protocol.md row 60). The flat path (no corner) runs the rule too; the bench
  AUTO SET of 14:19 that ended on Auto can be read from these bytes.
- Frequency response: the AUTO SET note reads "No corner from 100 Hz to 10 MHz" without ": span kept" (owner 14:19;
  96eb3e5).
- Screenshots of menus: READ_SCREEN and the GET_* commands that only read state are answered inside the open menu,
  dialog or screen, which stays open; state-changing commands still close it as since 0.2.78 (ce78bc9;
  docs/protocol.md row 63). A screenshot of Settings now shows Settings.

##### 0.2.93 - 2026-10-20 (protocol 1.24; BODE_CTRL answer 50 bytes)

- Frequency response: AUTO SET chooses CH2 range Hold when the response inside the span it found fits one range,
  and Auto otherwise (owner 2026-10-20 13:33; d51979d, 0842b95). Hold is chosen when the CH2 levels measured in that
  span spread less than 20 dB, on the most sensitive range whose full scale is at least 1.5 x the largest level. RUN at
  such a span then switches no relay. The Sweep fold-out's CH2 range row reads the held V/div, or "Auto". A held
  point that drops far below the range is flagged ch2_small as before; switch to Auto by hand then.
- Frequency response: the sweep counts planned and unplanned CH2 range switches separately (d51979d, 63b40a6). A
  planned switch is a range change between neighbouring points that the range plan prescribes; an unplanned one is a
  step after a clip or a drop, or the ranging of a fresh sweep. READ_BODE's header count is the unplanned ones;
  BODE_CTRL's answer grows to 50 bytes, with the planned count in bytes 48..49 (mcp `BodeCtrlResp.planned_switches`,
  docs/protocol.md row 60). On the bench RC a RUN sweep should read 2 planned, 0 unplanned.

##### 0.2.92 - 2026-10-20 (protocol 1.24, unchanged)

- Frequency response: in the Overlaid display variant the slider track shows AUTO SET's overview as both curves, the
  magnitude in cyan over the phase in pink, each fitted to the track's height (e0ab998; owner 2026-10-20 13:35, draw
  order 13:36). Magnitude only and Phase only show that one curve, as before. Flagged points are grey for both curves.

##### 0.2.91 - 2026-10-20 (protocol 1.24; BODE_CTRL answer 48 bytes)

- Frequency response: one bad record no longer moves a channel to a coarser range (3b363b2). CH2 steps up only when a
  second record on the same range clips too. In the check after the pre-scan, a clip on an off-centre record moves the
  offset instead of the range. Rail samples on a small signal never leave a channel at 5 V/div; on the bench, the first
  sweep after loading had ended with both channels on 5 V/div. A step down that failed is remembered with the range
  plan and not tried again on the plan's later sweeps.
- Frequency response: captures trigger at CH1's expected mid-level instead of code 128, where the post's signal could
  sit below the trigger level during the pre-scan (3b363b2). A capture that ends on the auto time-out is taken again
  with the trigger at that record's own mid-level.
- BODE_CTRL's answer grows to 48 bytes with the latest sweep's capture statistics (3b363b2, b52ca2a). It counts the
  captures, how many ended on the time-out, and how many were taken again for leak or another reason; mcp
  `BodeCtrlResp`, docs/protocol.md row 60.

##### 0.2.90 - 2026-10-20 (protocol 1.24, unchanged)

- Frequency response: one bad record at the start of a sweep no longer leaves a channel on too coarse a range for the
  whole sweep (802cc4a). Bench 2026-10-20 13:10: CH1 ran on 2.5 V/div with ch1_low on most points, or CH2 on 2.5 V/div
  everywhere. The check after the pre-scan now measures a clipped or saturated channel again before stepping it up. A
  channel that is not clipped moves to the finest range its signal fits, so CH1 lands on 0.5 V/div on the RC.
- A range plan where CH1 is below 20 codes under 2 MHz, while a more sensitive range was still free, is not kept; the
  next sweep ranges again.

##### 0.2.89 - 2026-10-20 (protocol 1.24, unchanged)

- Frequency response: the sweep's captures trigger on CH1 rising at mid-scale, as the host tool's do (1d4c268).
  Before, the sweep used the Scope view's trigger level. When that level was off the signal, a capture could start on
  the auto time-out, and such a record was spliced from two captures (bench 2026-10-20 12:35: 5 of 8 at 21.6 and
  31.6 kHz). That gave the points read unsettled / incoherent and |H| varying by up to 0.4 dB from sweep to sweep. The
  Scope view's trigger source, edge and level come back on leaving the mode.
- Frequency response: the range plan settles after one sweep (4e3f8ff). A point measured on its planned range that
  clips is measured once more before CH2 steps up. A point under the floor steps down as far as it needs in the same
  sweep; up to 0.2.88 it stepped one range per sweep, so ten RUN sweeps read 6, 6, ..., 1, 1 switches on the bench. An
  incoherent record is taken once more.

##### 0.2.88 - 2026-10-20 (protocol 1.24, unchanged; GET_DECIM divider = the FPGA's)

- Decimated captures no longer come back as a whole record of 0xFFFF after a configuration change (fpga-gen10's
  "First-record saturation", bench 2026-10-20 10:52 .. 12:08). The arm computed N and the decimator shift from the UI's
  rate table whenever the session had forgotten a host's raw divider (a UI time/div snap without a 0x0D write clears
  it), while the FPGA kept the raw divider: S 7 or 9 at D 4095 saturates every word. The decimation configuration is now
  derived from the divider the FPGA holds, tracked at the bus (61af5dd), and every arm with the filter on writes the
  shift 0x54, so a stale shift cannot survive an arm (1299f7a). GET_DECIM bytes 16..23 and 31, GET_CAPTURE_INFO's
  divider and READ_TRACE's UI divider report that divider. The FPGA write trace (event 22) logs 0x54 and 0x55, and
  GET_LINK_STATS 65 counts them with the filter writes (1299f7a). The Bode engine rewrites 0x0D when the FPGA holds
  another divider than its own record (2ba6566).

##### 0.2.87 - 2026-10-20 (protocol 1.24, unchanged)

- Frequency response: repeated sweeps reuse the range plan, so the relays stay quiet on an unchanging circuit (owner
  2026-10-20 11:51 / 11:52; 53447c4). Every sweep at the same span, points, Settle and CH2 mode (RUN, Single sweep,
  AUTO SET's final sweep) skips the pre-scan and starts each point on the ranges its previous result used. CH2 switches
  only when a point clips or drops below the floor (30 % of full scale on the next range), and that point's plan
  follows. The first sweep after a settings change, after a cancelled sweep that left the plan incomplete, or a thru
  sweep ranges from scratch, as does any sweep after one where CH1 clipped or the pre-scan left CH1 on too coarse a
  range. READ_BODE's switch count shows it: on the RC, 2 on the first sweep, 0 afterwards.
- Frequency response: the device flags points as the host tool does (1094c77, 8bf9a9f). The thresholds were already the
  host's; the device now also has the host's rules for a flat or toneless record. A suspect record (the 0x153A
  first-record artefact) is taken once more, a dead CH1 reads incoherent, and the settle check skips record halves
  without a CH1 tone. After a range change the front end now gets the host's settling time (100 ms; 50 ms up to
  0.2.86). The bench sweep of 12:05 had flagged unsettled / incoherent points exactly after the CH2 range changes.

##### 0.2.86 - 2026-10-20 (protocol 1.24, unchanged)

- Frequency response: AUTO SET never ends in RUN (owner 2026-10-20 11:47; a119035). After the overview and its finer passes
  it runs one sweep at the found span, Settle and CH2 range and returns to STOP with the chart and the cards standing;
  an inconsistent result still stops with its note. The AUTO SET button reads "Auto..." until that last sweep ends; a
  second tap, STOP or "Stop sweep" end it as a single sweep (the table keeps what it has). RUN stays the explicit
  repeat. READ_BODE's view bit 1 ("RUN repeats") reads 0 during and after AUTO SET.
- Frequency response: the Single sweep row's red "Stop sweep" counts the sweep in progress, "0 / N" upwards (0fc2e88).
  On 0.2.85 it sometimes stayed at "50 / 50" (bench 11:54): it counted the table's points, which a sweep on the same
  span keeps from the previous sweep until it overwrites them. The Sweep card and the cards' "sweeping" state use the
  same count.

##### 0.2.85 - 2026-10-20 (protocol 1.24, unchanged)

- ACQ menu: switching the Filter back to Off brings the memory depths above 6000 back at once (e125cf2). A filter hides
  them (the 16-bit record halves the memory); since 0.2.64 they stayed hidden after Off until something else redrew
  the menu (owner, 0.2.76). The Memory column is redrawn on every Filter change.
- Spectrum zoom ladder: the 2.048 s capture limit counts the whole record, memory depth / fs, not the FFT's N samples
  (5bfe097). At 16k memory the ladder took 2 kSa/s, 8 s per record; it now stops at 10 kSa/s there (at 0 Hz the
  narrowest span is 1 kHz with 3000 samples, 2 kHz with 6000 or 9000, 5 kHz from 12000). A memory depth change sets
  the ladder's rate for the shown span at once (it waited for the next zoom step); a rate picked by hand still holds.
  The FFT length is not in the rate and changes only where zooming in ends.
- Spectrum MEASURES: new Capture card, the time one record takes (memory depth / fs, e.g. "15.00us", "1.500s"), on by
  default after RBW (c449a5c). Its place in the row is kept in settings word 217; older settings put it last.

##### 0.2.84 - 2026-10-20 (protocol 1.24, unchanged)

- Frequency response, AUTO SET never loops (owner 2026-10-20 11:23, after an RC AUTO SET on 0.2.83 ran 41 sweeps with
  the relays clicking; 9079725, 071c206). `bode_auto_span` drops an absurd point (more than 20 dB from both valid
  neighbours: a bad record), takes the reference level from the median of the three lowest-frequency valid points and
  counts a resonance's peak only with a valid point on either side. A pass that is not consistent ends AUTO SET in STOP
  with the settings kept (not RUN) and a warning: "Auto set: no consistent response. Check wiring" (two absurd points,
  one where the reference is taken, CH2 ranging that bounced, a finer pass that finds no band or reads the peak more
  than 6 dB lower), "Auto set: no response: CH2 tip on the DUT output?" (the old text with the prefix), "Auto set: CH1
  level low: CH1 tip on the DUT input?", "Auto set: peak not confirmed: sweep by hand" (also when the three sharp-tank
  passes do not resolve the band).
- Frequency response, Single sweep stays on the CTRL page (owner 2026-10-19 21:32; 071c206): the Sweep panel stays
  open while the sweep runs and the plot updates around it; the button reads what a tap does in the RUN/STOP colours:
  green "Single sweep" / "about N s", green "STOP after this sweep" while RUN repeats, red "Stop sweep" / "n / N" during a
  single sweep (a tap stops it after the capture in progress), grey "during AUTO SET". Page one's RUN/STOP shows STOP
  meanwhile.
- Frequency response, the generator after a sweep (071c206): the engine leaves the pin off at the end of a sweep while
  the chip showed the user's generator; the view now puts the user's generator back on the pin whenever no sweep runs
  any more, so the pin does what the chip shows (bode-ui.md section 7).
- Frequency response, "CH1 level low" names its cause (071c206): "CH1 level low at 2.5 V/div: sweep again" when CH1 was
  ranged coarser than 0.5 V/div (the pre-scan artefact of hardware-status 2026-10-20 11:16), the DUT-loads text only at
  0.5 V/div or finer at or below 2 MHz, "CH1 level low above 2 MHz: the x1 probe rolls off" above.

##### 0.2.83 - 2026-10-20 (protocol 1.24, unchanged; reason 8 text)

- Frequency response: AUTO SET and device sweeps no longer end in the pre-scan with "ADC readout fault" on a clean
  readout (51ab2a4). The engine took its clip flag from the readout's `ADoverload`, which stays set from any earlier
  readout (a clip in the Scope view, an earlier sweep, one saturated record) until the Scope view clears it: every later
  capture counted as clipped, the pre-scan stepped both channels down to 5 V/div and the 0.2.71 rule fired (bench
  2026-10-20 10:52 on 0x153A; the 10-19 20:51 sweeps with every point clipped fit the same flag). Clipping is now judged
  from the measured record's own minimum and maximum only. Reason 8 comes from the capture self-check on 0x153A+ (0x36
  outliers flagged on an engine capture at 200 MSa/s, or a core flagged 3 times within a minute), at any point of the
  sweep; a clean self-check with a small signal gives flagged points (ch1_low, clipped), not a fault. Bitstreams
  without the self-check keep the 0.2.71 rule on the record's own rail samples.
- Host captures, READ_TRACE's per-channel overload bits and GET_STATUS bits 6-7 report the latest readout of the
  channel instead of any readout since the Scope view last cleared the flag (51ab2a4).

##### 0.2.82 - 2026-10-20 (protocol 1.24, unchanged)

- The "Host command: menu closed" note is gone (owner 2026-10-20 10:31: not wanted): a host request still closes the
  scope's menus, fold-outs and dialogs by their cancel paths, now silently; the yield counters (GET_LINK_STATS 68-69)
  stay. The MCP menu caveat no longer quotes the note (ffc8221).
- Spectrum ladder: a pan (plot drag, slider drag, tap to jump in the track) never changes the sample rate or time/div;
  it is clamped to the current axis 0 .. fs/2, which the slider track shows. The rate is derived from span and centre
  only at zoom steps and by AUTO SET; to look above the axis, zoom out and in again (owner 2026-10-20 10:24, bench on
  0.2.80: the rate changing mid-scroll felt janky). Entering the view keeps a panned cell while the rate is unchanged.
  test_spec_zoom covers pans from every starting cell, the clamp at both ends and a zoom after a pan (9294f9e).

##### 0.2.81 - 2026-10-20 (protocol 1.24, GET_HEALTH byte 106 bit 5 added)

- Capture-stage training over a band of codes (3e5a2a1): the wizard's zero step parks the quiet input at codes 120, 124,
  .. 140 by the offset PWM and takes two 8000-word captures per stage 2..5 at each point; the 0x36 counts are summed per
  core and stage, clean = sum 0. Bench 2026-10-20 on 0x153A: CH1 A4 garbles only at codes 127..135 and not in every
  capture, so 0.2.79's single capture at the centre kept A4. The pick takes, per core, the clean stage inside the widest
  clean run with margin on both sides (3 or 4 before a reserve, the power-on stage only as the tie-break): expected on
  the owner's unit "CH1 A3 B4, CH2 A3 B4" (0x08E3). The wizard shows "CH1: training capture stages..." (about half a
  second longer per channel).
- In operation (3e5a2a1): a core the self-check flags in 3 captures within a minute sets GET_HEALTH 106 bit 5 (REPEAT);
  the Diagnostics Calibration verdict turns amber with "run Calibrate", the Calibration page line and the report say
  so, and event 23 is logged once per core instead of whenever the flagged set changes. Cleared by a saved training.

##### 0.2.80 - 2026-10-20 (protocol 1.24, unchanged)

- Capture-stage training and self-check: the FPGA outlier threshold (0x64) is written as 32 codes instead of the power-on 8.
  Bench 2026-10-20 on 0x153A: CH2's analog noise at 5 V/div near code 128 is about 3 codes rms, which saturated the 0x36
  counters at 8 on every stage and made CH2's training fail; 16..48 read 0 on a clean stage set and hundreds on a bad one
  (CS_THR_USE, cap_stage.h).

##### 0.2.79 - 2026-10-20 (protocol 1.24, docs/protocol.md section 14 row 64)

- FPGA 0x153A capture stages (firmware/AGENTS.md section 54, docs/protocol.md section 5.1): detected as caps bit 19
  CAPTURE_STAGES and features bit 7 on 0x153A..0x153F. At boot 0x64 = 8 and 0x63 = the value stored with the
  calibration when it was trained on the running bitstream, else the power-on 0x08E4. After every accepted 200 MSa/s
  capture the firmware reads the 0x36 outlier counts and flags a core whose count exceeds its chip partner's by more
  than 8 (GET_HEALTH grows to 124 bytes, layout 2; event 23; the Diagnostics Calibration line and the report). The
  calibration wizard trains the stages first in each channel's zero step (code 128, range 0, quiet input checked;
  stages 2..5 per core, the B reference bit as a fallback); a core with no clean stage fails with "ADC readout fault
  near code 128: check the FPGA bitstream". Save stores the value in sector 708 bytes 488..503 ('ACAP' trailer; GET_CAL
  grows to 364 bytes); Cancel and CAL_PROBE put the previous value back (381dd8a).
- EXT trigger on 0x153A: the legacy shift is 12 samples at 200 MSa/s and 14 at divided rates (4 / 8 before), the
  filtered lag 40 ns longer; 0x53 bits 3 / 4 are written 0 there (381dd8a).
- The calibration wizard measures the zero at the centre PWM (code 128) again on every bitstream: 0.2.67's two-point
  off-centre zero is removed (owner 2026-10-19 20:30, fail fast), CAL_PROBE byte 248 is always 0 (381dd8a).
- MCP: GET_HEALTH layout 2 and GET_CAL 364 decoded (`HealthResp.describe_capture`, `CalResp.describe_capture`),
  `scope_health` names the stages and a flagged core, capture tools add a caveat when the last full-rate capture was
  flagged, event 23 in words; the simulator's `al3c` variant models 0x153A (f519c17). Vector `resp_get_health_1_24`
  (1d67d8a); docs/protocol.md row 64 (4da103a), firmware/README.md 6.4 (0a3f764).

##### 0.2.78 - 2026-10-19 (protocol 1.23, docs/protocol.md section 14 row 63)

- Host commands leave the scope's menus (owner 23:27; docs/ui-guidelines.md section 4, docs/protocol.md section 14
  row 63): a request that needs the main loop while a menu, fold-out, dialog or screen is open no longer gets E_BUSY.
  Every modal loop leaves by its own cancel path (a menu closes, a dialog answers Cancel, Settings goes Back, the file
  viewers Return, the first-run screen Later, the calibration wizard Cancel between steps, nothing written), nested
  ones one after the other, then the request is answered and the screen says "Host command: menu closed" for 4 s.
  E_BUSY stays, with the reason as detail and text, while a calibration measurement or a file save runs, in USB drive
  mode, and when the UI does not reach its main screen within 1.5 s. GET_LINK_STATS 68-69 count yields and refusals
  (0493025, 888324c).
- MCP: the "close it on the scope and retry" advice only for firmware before 0.2.78; on 0.2.78+ a tool says in its
  caveats that a menu was closed, and E_BUSY messages give the scope's reason. The simulator yields the same way
  (0f63317).

##### 0.2.77 - 2026-10-19 (protocol 1.22, unchanged)

- Spectrum zoom: span drives the sample rate (docs/ui-guidelines.md section 2, owner 2026-10-19 23:09). The span steps
  through 1-2-5 values (1 Hz .. 20 MHz, then the whole 0 .. 25 MHz axis) about the centre; a drag or the slider pans
  the centre. After every zoom or pan step, while running or in Single, the rate is the slowest whose fs/2 covers the
  stop frequency (centre + span/2) and whose capture of N samples takes at most 2.048 s, so zooming in now lowers the
  rate and zooming out raises it, and a pan across a rate boundary moves the rate. The ends are plain stops: the whole
  axis at 50 MSa/s; zooming in stops where the next span would need a capture over 2.048 s or hold fewer than 16 bins.
  A rate picked in the ACQ menu holds until the next step. Stopped, the record keeps its rate ("Stopped: press RUN to
  zoom further"). AUTO SET picks a ladder cell from 0 Hz. The Span and Center cards show the cell; the FFT length row
  reads "(record)" when the record limits it (52c1c76, ladder and tests 3ec9e17, rule 4a85e8a).

##### 0.2.76 - 2026-10-19 (protocol 1.22, unchanged)

- Scope slider: a still tap in the track outside the window now jumps the window there, as in the Spectrum. 0.2.73 ran
  the jump only once the finger had moved past the dead band, so a tap did nothing; the jump now happens at touch-down
  (ccddf2e).
- Scope zoom: time/div drives the sample rate (docs/ui-guidelines.md section 2, owner 22:20-22:24). While running or
  in Single, a tap zoom step or an ACQ menu time/div box sets the time/div and the ladder's rate for it: the fastest rate
  whose record, at the memory depth kept, covers the ten divisions with at least ten samples per division. Zooming out
  past the record lowers the rate, zooming in raises it, and the ends (50 ns/div at 200 MSa/s; 200 ms/div at the roll
  boundary) are plain stops. The ACQ menu's rate boxes stay for a manual choice until the next zoom step; the snap notice
  stays. Stopped, the record keeps its rate and the zoom steps through what it can show ("Stopped: press RUN to zoom
  further" at its limit). A tap no longer enters or leaves roll mode. The host's SET_TIMEBASE by UI index is unchanged
  (da24d91, rule 4eab9cc).

##### 0.2.75 - 2026-10-19 (protocol 1.22, unchanged)

- Spectrum: the colour legends of the Waterfall and Density variants are gone (owner, 2026-10-19 22:28: the blue ->
  red -> white scale is understood and nobody measures from those views). The warning line stays where it was and the
  rest of both variants is unchanged (6a85fb4).

##### 0.2.74 - 2026-10-19 (protocol 1.22, unchanged)

- Slider track geometry, owner decision 7 (docs/plans/slider-overview.md section 2 and 10 F item 7, after looking at
  0.2.73 on the unit): the window is a box again, 1 px white lines on all four sides with a 1 px black margin around
  it, and the track's own top line at y 452 is gone (the plot pane's outline is the separation). The track is x 2..727
  by y 452..471 (20 rows, was 19); the overview is mapped on all 20 rows, dimmed outside the box and in full colour
  inside its lines (y 454..469, 16 rows). Same in the Scope, the Spectrum and the Frequency response; tap to jump, the
  drags and the hit areas are unchanged (de8f49c, mockups 9e8ffdd).

##### 0.2.73 - 2026-10-19 (protocol 1.21, unchanged)

- Slider track overview (docs/plans/slider-overview.md, owner decisions 10-19 21:20 and 21:36): the slider row under
  the plot keeps only its top line; the track is the whole row, x 2..727 and y 453..471, in the Scope, the Spectrum and
  the Frequency response, and the window is two 1 px edge lines over its full height. A drag still moves the window with
  the finger (a 10 px drag is now 82 samples where it was 83: the track is 726 px, was 720) (a5c875e).
- Scope: the track shows the min / max envelope of each enabled channel over the whole record on the plot's own vertical
  scale, in full colour inside the window and half intensity outside; not in roll mode, X-Y or the slow-rate branch with
  1.00o5's fixed window. It replaces the row of yellow "~" glyphs 1.00o5 drew in the track (decoration, not data)
  (5aa5093).
- Spectrum: the track shows the spectrum over the whole displayed axis (0 .. fs/2 capped at 25 MHz) from the FFT the
  view already runs, the shown span in full colour (2044a49).
- Frequency response: the track shows AUTO SET's overview (magnitude; the phase in Phase only), fitted to the track's
  height, flagged points grey; kept until the next AUTO SET or power-off, cleared by Restore default settings, nothing
  before the first AUTO SET; a cancelled AUTO SET keeps the previous one (2b9dad9).
- Tap to jump: a tap on the slider row outside the window centres the window there (all three modes), and ends like a
  drag: the Scope scrolls, the Spectrum pans, the Frequency response sweeps the new span. The cards and the band above
  them keep their taps (b3fa8d2).

##### 0.2.72 - 2026-10-19 (protocol 1.22, docs/protocol.md section 14 row 62)

FPGA bus contract fixes (fw-bus, firmware/AGENTS.md section 48; not benched).
- Every FPGA readout makes the dummy strobe after the 0x1F pointer write (`fpga_bus.c`). The scope trace, the spectrum,
  READ_TRACE and the 16-bit trace were one word (two samples) late with a stale first byte on every bitstream, 0x1539
  included; they now hold the same words as READ_RAW and the averaged trace (5f38d23).
- The UI record start is (trigger address - pretrigger words) mod the ring. 1.00o5's wrap constants were one word off on
  stock and up to hundreds of words off on AL3 / EF2 when the trigger address lay near the ring start (5f38d23).
- The pretrigger and total words are written before the sampling reset as well as inside it, on every bitstream: on
  0x1532..0x1536 a changed pretrigger was lost at slow rates (record shifted by the difference) (5f38d23).
- EXT trigger at the plain (unfiltered) rates: the record is shifted by the ADC pipeline (4 words, 2 at 200 MSa/s), so
  the edge sits at the trigger point instead of 10 samples after it; switching a channel on or off keeps EXT as the
  source (7833312).
- On 0x1538+ a capture during which the sample rate or filter was changed is judged by its data instead of being
  re-taken for the encode self-check's sticky bit; the per-write trace (event 22) is off unless switched on with
  GET_EVENT_LOG, and the writes are counted in GET_LINK_STATS 64-67 (d6de414).
- The ADC core order counts as verified (GET_INFO caps bit 12 clear) only on 0x1538+ that report it at boot; a bitstream
  reporting another convention is flagged and checked by its data (267c1be).

##### 0.2.71 - 2026-10-19 (protocol 1.21, unchanged; READ_BODE reason 8)

- Frequency response: a single sweep shows RUN on the chip (never WAIT, whatever the trigger mode) and STOP on the
  button, its cards read "sweeping" until its table is complete, and STOP ends any sweep after the capture in progress
  (no re-centring, retry or range step follows; a STOP in the pre-scan ends there), owner 10-19 20:00 (92821ad,
  4d6c0e6).
- Frequency response: a pre-scan that reaches 5 V/div with a channel still clipping and its fundamental under 20 codes
  ends the sweep with "ADC readout fault: see Diagnostics", READ_BODE reason 8 (the owner's fail-fast rule; on 0x1539
  the A cores' rail values gave a table of flagged points), mcp BODE_REASONS 8 with a caveat (92821ad, 4d6c0e6, 92ed2b9).
- Frequency response AUTO SET: a cancel (second tap, STOP, leaving) gives the previous table back; a band the overview
  cannot resolve is measured again on finer passes around f0 (f0 / sqrt(10) .. f0 sqrt(10), / 1.1 .. x 1.1, / 1.03 ..
  x 1.03; 20 points each) before the span and Settle are set: a Q 50 tank gets f0 (1 -+ 4 / Q) and High Q instead of
  half a decade (92821ad, 4d6c0e6).
- Frequency response top bar (bode-ui.md 7): ACQ chip "Set by / the sweep" with a one-line dropdown; the generator chip
  shows the tone being measured, its dropdown "Driven by the frequency response sweep" while sweeping; the trigger menu
  adds "Not used by the sweep" (84a2d65, 4d6c0e6).
- Frequency response CTRL page: Trace style Lines (default) / Dots at y 245 (the Scope's construction; flagged points
  stay grey loose dots), Grid moves to y 305; settings word 216 (84a2d65, 4d6c0e6).
- Grid lines mean something (docs/ui-guidelines.md section 3, `bu_fgrid`): log axes at the decades with 2 and 5 lines
  under three decades, linear axes at the label steps, in Frequency response and Spectrum (84a2d65, 4d6c0e6, 3d76e14).
- Spectrum: the slider row under the plot (the shown span as a window over 0 .. min(fs/2, 25 MHz), a drag pans the
  centre), plot y 50..402 in 8 divisions of 44 px, labels at y 406, cards at the Scope's y 426 (3d76e14).
- Frequency response: Move fast sets the cursor drag step; MEASURES changes show at once; before the first sweep the
  READ_BODE header's settings fields are the settings in effect, the ones the estimate describes (4d6c0e6).

##### 0.2.70 - 2026-10-19 (protocol 1.21, unchanged)

- READ_SCREEN (0x0401) is built: the SCREENSHOT capability is set and `scope_screenshot` returns the panel's 800 x 480
  RGB565 framebuffer (`maindisplaybuffer`) in 12 requests of 40 rows; E_BAD_ARG for rows outside 0..480, E_OVERFLOW
  above 41 rows, E_BUSY while a menu is open. Bench pending: T9, the pixel format against the screen (350823e).

##### 0.2.69 - 2026-10-19 (protocol 1.21, unchanged; provisional number)

- Frequency response mode (the on-device Bode plot) redesigned per docs/plans/bode-ui.md and the owner's final decisions
  (firmware/README.md "Frequency response"). The main menu row reads "Frequency" / "response" with a low-pass response
  icon; a tap on the grey row says why (70d3dec). One pane with magnitude in dB on the left axis and phase in degrees on
  the right axis, no legend, curves in their axis colours, both scales from the data with the top division kept free for
  the warning line; Display fold-out: Overlaid, Magnitude only, Phase only, and Frequency axis Log / Linear (5d262b7).
- The right bar keeps its meanings: RUN/STOP = continuous sweeps / stop after the point; AUTO SET = an overview sweep
  (100 Hz .. 10 MHz, 20 points) that sets Start, Stop, Settle and CH2 range and then runs (`bode_auto_span`, 7772b64);
  T CURSOR = cursors C1 and C2 with flags and a C1 / C2 / C2-C1 readout box at the bottom left; MEASURES = the mode's
  list of ten (Level, -3dB, BW, Peak, Q, Ph45, Ph90, Ph180, Sweep, Thru; defaults -3dB, Peak, Q, Level); SAVE WAVE =
  the sweep table as bode/FR00001.CSV; V CURSOR empty (bbf12f1, 5d262b7, 70d3dec).
- CTRL page: Display, Sweep (Single sweep with its estimated duration), Thru, Grid. A slider row under the plot (owner)
  pans Start and Stop over 1 Hz .. 10 MHz and re-sweeps. One two-line instruction before the first sweep; warnings
  rewritten to at most 50 characters with the action (5d262b7).
- Settings: word 220 bits 3..6 (Display variant, cursors, frequency axis), words 213..215 (the MEASURES list); Restore
  default settings now resets the mode's words (70d3dec).
- Time/div is viable only with at least ten samples per division (owner, bench: 100 kSa/s at 10 us/div drew one sample
  per division and a wobbling edge). 200 MSa/s reaches 50 ns/div; 20, 10 and 5 ns/div snap to 50 ns/div with the notice,
  also for a host SET_TIMEBASE (070e250).

##### 0.2.68 - 2026-10-19 (protocol 1.20, unchanged; provisional number)

- UI polish batch 2 (firmware/README.md "Screens: UI polish batch 2"). RUN/STOP follows the host (95c1033): the top bar
  chip and the right bar button take one run state that includes a host acquisition in progress, and every pass redraws
  a stale one; the chip reads RUN while the PC captures. The button now shows the action: green "RUN" while stopped,
  red "STOP" while running (owner exception to red-is-destructive). STOP during a host capture aborts it.
- Main menu: Settings uses the Other settings spanner icon; the Scope sine is 2 px shorter, over grey axes (ec9f319).
- The time/div snap after a sample rate change takes the same path as a manual time/div choice, with a host test
  that both leave the same state (a9daba6). Owner report: after the snap the trace cycled until time/div was set by
  hand once. Bench to confirm.
- Screen brightness: the sun and the brightness slider are one setting (d51dcb7). The sun toggles 100 % and the value
  it came from; the slider shows the current value. The settings sector's max-light byte now holds that value
  (0x80 | value); an older sector with max light on loads as 100 %.
- Calibration wizard: "Step M of N" on the title line. Diagnostics > Calibration: the four buttons in one bottom
  row, Clear calibration last (3dc0ed9).
- Main menu: Bode plot is the third mode row (owner decision; 1972245), entered and left like Scope and Spectrum
  analyser; eight rows at 52 px. The generator menu's "Bode plot" row is gone. Grey on bitstreams without the filter
  and DDS.

##### 0.2.67 - 2026-10-19 (protocol 1.21 provisional, docs/protocol.md section 14 row 61)

- Fixed: the calibration wizard's Zero level step failed every time on FPGA 0x1538 ("CH1: too much noise, range 1 at
  200 MSa/s: core B 7.2 codes", "CH2: the input is not at 0 V"). Cause (bench with CAL_PROBE and a READ_RAW offset
  sweep): at 200 MSa/s some FPGA readout lanes mix the bits of two successive samples that straddle code 0x7F / 0x80,
  giving outliers up to the rails only while a core's mean sits at 126..133; the zero step parked the zero exactly at
  128. The zero is now measured as the mean of two points 12 codes either side of 128 (the PWM split from the range's
  own slope), which is exactly the zero at the centre in the linear model: the stored calibration means the same.
  Rail samples only at full rate with the gated reading at the same PWM quiet and near 128 now say "ADC readout fault
  near code 128 (FPGA 0x1538): flash the fixed bitstream" instead of "the input is not at 0 V". The bitstream fix is
  fpga-gen8's (c22896c).
- Added: CAL_PROBE (0x0402), the calibration wizard's zero measurement from the host through the wizard's own code
  (`cal_range`), nothing stored: one channel and range (mode 0), or the whole zero step in the wizard's screen context
  (mode 1). It returns all eight measurement points and the zero split with PWM, per-core mean, RMS, RMS inside the captures,
  lowest / highest code and clipped samples, plus A/B switches for the FPGA bus readout (settle reads, a write strobe
  before each sample strobe). `firmware/tools/cal_probe.py` runs it and decodes it (28158ea, 448c08c, cf3f9e2, b67219c,
  8802b79).
- Fixed: the request after a CAL_PROBE got E_BUSY "UI busy" (the probe runs seconds inside one main-loop poll and the
  modal watch counted that); the watch restarts after it (b67219c).
- Changed: a failed channel in the wizard's Zero level step gets a small note under its result line: range, rate,
  measurement point, PWM, and per core the raw mean with its lowest..highest code and clipped samples (789da66).
- Fixed: the wizard's measurement batch writes a raw host divider (SET_TIMEBASE raw) and the time base back
  afterwards, as the class probe does (789da66).

##### 0.2.66 - 2026-10-19 (protocol 1.20, docs/protocol.md section 14 row 60)

- Added: a Bode plot on the scope. The generator menu has a fourth row, "Bode plot": it opens a mode that sweeps the
  calibration post's square from Start to Stop and plots H = CH2 / CH1 as magnitude and phase over a log frequency axis,
  with the -3 dB, peak and phase-crossing markers, a cursor (tap or drag on the plot) and cards for f, |H|, phase, the
  -3 dB frequency (or the peak and Q) and the progress. RUN repeats sweeps, STOP ends after the point in progress, AUTO SET
  runs one sweep. The CTRL page holds Sweep (Start and Stop in 1-2-5 steps, Points 10 / 20 / 50 / 100, Settle Fast /
  Normal / Resonant / High Q, CH2 range Auto or Hold, Run sweep) and Thru (measure with both tips on the DUT input, apply,
  clear). The sweep is the host tool's (`scope_bode_sweep`): the same frequency plan, the pre-scan and ranging, the
  background capture, the settle retry, CH2 auto-ranging with the splice and the same quality flags, without a PC.
  Leaving the mode gives the generator, the channels, the time base, the trigger source and RUN / STOP back. The
  settings are kept in settings words 219-220. The wiring is shown in the plot until the first sweep (DUT ground on the
  probe ground clips). Needs the decimation filter (AL3 0x1534+). (bode_dsp.c, bode_sweep.c, bode_view.c, pc_bode.c)
- Added: protocol 1.20, BODE_CTRL (0x0211: settings, run one or repeated sweeps, stop, abort, thru
  measure / apply / clear, open / close the view; answers the state and the estimated duration) and READ_BODE (0x0212:
  the table of the latest sweep, 20 bytes per point: the DDS period M, f, |H|, phase, V1, V2, ranges, flags). GET_STATUS
  `display_mode` 5 = Bode plot; features bit 6 = the bitstream can run it.
- Tests: `host_tests/test_bode.py` checks the device planner against `docs/bode-plan-vectors.json` and 3300 random plans of
  the host tool, and the device's H, levels, noise, leakage and half-record check against `measure_pair` on the
  simulator's RC (within 0.002 dB / 0.002 deg); `host_tests/test_bode_sweep.c` runs the engine on a DUT model (RC,
  divider, wiring B saturation, Hold, STOP, thru). Two new request vectors (`req_bode_ctrl`, `req_read_bode`).

##### 0.2.65 - 2026-10-19 (protocol 1.19, unchanged)

- Measurements v2 (8749ffe; firmware/README.md "Screens: Measurements v2"). MEASURES now opens a list per mode: the
  Scope's twelve measurements per channel, and in the Spectrum analyser (where the slot was empty) Peak, Level, THD and
  Noise per channel plus RBW, Span, Center and Time. The spectrum's choice is saved in settings words 221..223.
- Cards show in the order they were chosen; the defaults now read Freq, Vpp, Vavg. The menu shows each chosen item's
  place. Older settings show their cards in table order.
- The cards keep to one row instead of stacking up over the trace: three per channel (six for CH1 while CH2's block
  is hidden), six in the spectrum. With more chosen, the last place reads "+N more".
- New spectrum cards: THD over harmonics 2..10 ("f0 too low" / "f0 too high" when it cannot be measured), the noise
  floor as the median bin level at the RBW, the shown span and its centre.
- The MEASURES menu is redrawn in the stock look with a title per mode and 44 px rows; Hide shows in the active
  colour instead of red.
- A card source hook (`ui_ms_set_source`) lets a future FPGA frequency / period counter feed the Freq and Period cards
  without UI changes. Nothing uses it yet.

##### 0.2.64 - 2026-10-19 (protocol 1.18 unchanged; provisional number)

- Fixed: after a sample-rate change in the ACQ menu the old time/div stayed although drawn grey, so the trace was cut
  off, zeros showed past the record end, the slider scrolled before the trace and the shape changed (owner, 1 kHz
  cal signal). The time/div is now viable by rule, derived from the record length (the record spans the trace area,
  at least one sample per division) instead of 1.00o5's table; a rate change snaps it to the nearest viable value and
  says "Time/div set to X for this rate"; grey boxes cannot be chosen; memory depth and Filter changes, the plot's tap
  zoom while stopped, SET_TIMEBASE, SET_TRIGGER pretrigger / total and SET_DECIM follow the same rule (5718015).
- Fixed: the trace window stays inside the record, and a record shorter than the screen stops at its end instead of
  drawing zeros; the trigger point drag reaches both ends of the record (5718015, d1f303f).
- Changed: the acquisition Filter is kept per mode (owner): Scope defaults to CIC2 without the FIR (no pulsing step
  overshoot on a square wave), Spectrum to CIC2+FIR; settings word 212. Old settings with the old default load as the
  new defaults; another saved choice is kept for both modes (5818b5b).
- Fixed: the Peak and Pro trace styles wrote past the 730-point trace buffers (29d61f1).
- Added: the record-position slider under the grid is drawn to scale and can be dragged (the window follows the
  finger); a channel can be grabbed on its drawn trace within 40 px, not only on its zero line; a 6 px dead band
  before a drag; handles never tap and a stroke on a trace does not change the time base; the tap bands stay but
  avoid the slider row and the measurement cards (b620113).
- Changed: the spectrum's pan honours Move slow; CTRL fold-out rows act on release (f690e42).

##### 0.2.63 - 2026-10-19 (protocol 1.19, unchanged)

UI polish batch 1, from the owner's walk-through of 0.2.59 (firmware/README.md "Screens: UI polish batch 1"):

- Changed: the main menu's Settings icon is a cogwheel (f58ff29) and the Scope icon a sine wave (70da62a).
- Changed: CTRL Grid is a whole-button toggle, green on and grey off, without the slide switch (bcb3007). The Display
  fold-out's X-Y icon is a tilted figure 8 (f71ede6). Trace style is grey and inert in X-Y (d513498).
- Removed: the Pro trace style. It drew the per-column minimum and maximum as outlines and looked like Linear on a
  normal signal; a saved Pro loads as Linear (8d508cd).
- Fixed: the ACQ menu's pass time collided with the Memory header and the first depth chip; it now sits under the
  column's rule (cf37f5d).
- Fixed: the Settings fold-out's brightness sliders closed the fold-out when the finger left the slider mid-drag; a
  drag now stays with its slider until release (1fb05fd).
- Changed: the Settings screen drops its header hedge and the note beside Restore; the Restore dialog's text fills
  the dialog's width (2830fc2). File message timeout left the fold-out and is set in Settings > Controls (1ecaef3).
- Changed: Diagnostics uses the Settings screen's header; fixed the battery icon being drawn over the page (ba116cf).
  The Calibration page shows the DC shift trim's state as the button colour and drops the DC supply note (d4345e8).
  The Developer page drops the Debug overlay switch; the flag stays for firmware work (32d17a9).
- Changed: the volts calibration shows "Step N of 6" at the top right of the title line (eb51787).
- Added: in Waterfall and Density the Display fold-out names the channel shown and switches between CH1 and CH2
  (6c82e0c).
- Changed: RUN/STOP shows the state, green RUN or amber Stopped, and follows a host start or stop; it stayed green
  when the PC stopped the acquisition (b1fe1fc).

##### 0.2.62 - 2026-10-19 (protocol 1.19, docs/protocol.md section 14 row 58)

- Fixed: on FPGA 0x1537 CH2 core A was garbled in about 40 % of 200 MSa/s captures, with no register write in
  between, and 0.2.61's check (after rate writes only) missed it. Every 200 MSa/s capture is now checked before
  anything reads it (screen, READ_RAW, calibration wizard, class probe) and re-taken when garbled, up to 16 times. On
  0x1532..0x1537 the check reads 250 words of the record (about 0.3 ms); the extra check conversion after each rate
  write is gone (9e7e53d).
- Added: support for FPGA 0x1538, which guarantees the core order (core B first) and checks its ADC encodes itself.
  The firmware reads its status byte (0x33) after every 200 MSa/s capture and checks the encode convention at boot.
  New caps bit 18 ENC_CHECK and features bit 5 (9e7e53d).
- Added: GET_HEALTH grows to 104 bytes with the check's mode, the last 0x33 byte, flags, and counts of captures
  checked, found bad and recovered. Event type 21 now carries the reason (data check, 0x33, boot convention), the
  number of re-arms and the caller (9e7e53d).
- Changed: Diagnostics FPGA line: 0x1537 in amber, "ADC core order differs: recalibrate after flashing 0x1538";
  0x1538 "encode check OK" or the failing pins; 0x1532..0x1536 now say "fixed in 0x1538" (9e7e53d).
- Changed: the READ_RAW / READ_TRACE interleave order is fixed at core B first (`interleave_order` 0) (9e7e53d).

##### 0.2.61 - 2026-10-19 (protocol 1.18, docs/protocol.md section 14 row 57)

- Fixed: after a sample-rate change the FPGA can garble one ADC core's 200 MSa/s data. This happens randomly on AL3
  0x1532..0x1536 and on CH2 core A on 0x1537 (fpga/al3/README.md "Findings" item 3). The wizard failed "too much
  noise" or "the input is not at 0 V" because of it. The firmware now checks one full-rate capture after every rate
  write: before the next UI conversion, before a host ARM, and before every full-rate point of the calibration wizard.
  When a core is garbled it re-writes the rate and checks again, up to 16 times. If the capture never recovers, the
  wizard says "ADC capture timing: the 200 MSa/s data stays garbled".
- Added: GET_LINK_STATS counters 62-63 (checks that found a garbled capture, and those that recovered). The event log
  has two new types: 21 (a garbled capture) and 22 (a trace of every 0x0D, 0x53, 0x56 and 0x01 write, with its
  caller).
- Changed: Diagnostics shows the FPGA line of AL3 0x1532..0x1536 in amber: "ADC capture timing race, fixed in 0x1537".

##### 0.2.60 - 2026-10-19 (protocol 1.17 unchanged)

- Changed: the Zero level instruction asks to disconnect everything, including anything on the calibration post.
- Known issue: on FPGA 0x1535 the Zero level step can fail with about 20 codes of noise on one ADC core per channel at
  200 MSa/s. The likely cause is the bitstream's A/B encode-phase race, which 0x1537 fixes (`fpga/al3/README.md`,
  `firmware/AGENTS.md` section 36). The measurement and the 3-code limit are the same as in 0.2.48.
- Changed: a noise or drift failure in the Zero level step names the range, the sample rate and the ADC core with the
  measured values, e.g. "CH1: too much noise, range 6 at 2 MSa/s: core B 3.3 codes, 1.1 per capture". "Per capture" is
  the noise inside one capture. The difference from the total is what moved between captures (27556e8).

##### 0.2.59 - 2026-10-19 (protocol 1.17 unchanged)

UX makeover step 4 (`docs/plans/ux-makeover.md` sections 6-6c; `firmware/README.md` section 5 "Screens: Diagnostics,
calibration wizard, first run" and 6.4).

- Changed: Diagnostics (Menu > Diagnostics) is a display mode of the main loop with the pages Status, Calibration, Log
  and Developer and a Back button. The PC protocol keeps working while it shows (the old screen was modal: main-loop
  commands answered E_BUSY), and the values update once a second. Status: the identity line (fw, git, commit time,
  protocol, serial, MMU and caches), the FPGA line, verdict tiles for Firmware (running image against the card's),
  Restarts, USB and Battery, the calibration verdict with the class gain ratio and the noise against provisional
  limits, and where the calibration came from; Calibrate and Save report to card. Calibration: the numbers per range
  and channel, the gains, the v4 tracking; Calibrate, Volts calibration, Clear calibration (keeps the volts factors,
  asks first). Log: the event log in words, restarts, SD card and unit counters. Developer: Debug overlay and Enter FEL
  now (asks first, nothing written to the card) (f95dbee, 5e8a5db).
- Changed: the calibration wizard is four screens (Zero level, CH1 gain, CH2 gain, Done) in one modal dialog over the
  dimmed scope: Cancel left, Calibrate right turning into Continue after a pass, retry after a failure, no Skip, Save
  calibration on the last screen; Cancel writes nothing, also during a measurement (95f440e).
- Added: an uncalibrated unit starts with a first-run screen (what was found, what calibrating needs, Later or
  Calibrate now) (5e8a5db).
- Removed: 1.00o5's "Load default settings value" start-up screen and the old diagnostics screen with its DEFAULT,
  RESTORE and RESET buttons and the hidden boot-mode touch areas; where each value went is listed in
  `firmware/README.md` section 5 (5e8a5db).
- Moved: the interim Baseline calibration row of the Settings fold-out (with 1.00o5's volts-calibration boxes beside
  it) and the Settings screen's DC shift trim row (0.2.55) to the Diagnostics pages (Calibrate, Volts calibration, DC
  shift trim); Dev mode is the Developer page's Debug overlay.

##### 0.2.58 - 2026-10-19 (protocol 1.17, docs/protocol.md section 14 row 56)

Support for the AL3 bitstream 0x1536 (segmented capture and hardware averaging, fpga-gen5; not flashed yet).
Built on 0.2.55 / protocol 1.16 and numbered 0.2.58 by the coordinator (0.2.56 is fw-ui2, 0.2.59 fw-ui4); the
protocol row number (56) is provisional, the coordinator renumbers it at the merge. Spec: `docs/protocol.md` section 14 row 56; README section 5 "Segmented
capture and hardware averaging". Nothing is benched.

- Added: version word 0x1536..0x153F gives caps bit 17 SEQ. Older bitstreams see no new FPGA command (65abebf).
- Added: the acquisition menu's Average uses the FPGA's averaging on 0x1536 when the record fits its accumulator
  (legacy records at the 3000-sample depth: filter off or 200 MSa/s): each displayed record is the mean of 2 to 64
  records (as many as fit 40 ms) instead of the per-pass software average. Other cases keep the software average
  (65abebf).
- Added: SET_SEQ / GET_SEQ / READ_SEQ (0x020E-0x0210) and READ_RAW addr_mode 3: host ARM runs N segments with a
  40-bit timestamp per segment, or averages N records per position (up to 65536 with the filter on); STOP ends a
  run and keeps its data (65abebf).
- Changed: GET_STATUS is 48 bytes (bytes 44-47: the bitstream's features word and the UI Average state), GET_DECIM 36
  bytes, GET_CAPTURE_INFO 96 bytes (the run of the capture) (65abebf).
- Changed: on 0x1536 the arm writes 0x0B / 0x0C and the sequencer registers before the sampling reset, so the
  write-clock side loads them at every rate (65abebf).

##### 0.2.56 - 2026-10-19 (protocol 1.16, unchanged)

The second step of the UX makeover (`docs/plans/ux-makeover.md` section 7 step 2; rules in `docs/ui-guidelines.md`;
README section 5 "Screens: CTRL page, fold-outs, chips, warnings, spectrum cards").

- Changed: the right bar's second page is the CTRL page in both modes: Display, Trace style (Scope) or Analyse
  (Spectrum), Grid, compact V+ / CH1 / V- and V+ / CH2 / V- steppers with 45 px of touch per half, 50 % TRIG (Scope;
  the slot is empty in Spectrum). Buttons that hold a value show it and open a fold-out beside the bar; a tap outside
  closes it. The waveform viewer's page keeps 1.00o5's V+ / V- and Show grid (a41ca39; geometry and texts host-tested
  in test_ui, 93f1b68).
- Changed: Display fold-outs with icons. Scope: Normal or X-Y, and a Phosphor switch with Persistence, Palette, Clear
  and the wfm/s readout under it. Phosphor combines with X-Y again (lost in 0.2.51) and is saved; it pauses in roll
  mode ("Not in roll mode") and comes back after. Spectrum: Spectrum, Waterfall, Density, saved (a41ca39).
- Changed: the spectrum's parameters are in the Analyse fold-out (Analyse CH1 / CH2 / both, FFT length, Window,
  Average, Scale, Ref level with - / +, Reset); Scale and Ref level sit below a line in the same fold-out, so both
  CTRL pages keep one geometry (a41ca39).
- Added: Grid on the CTRL page in every mode (a switch, saved); the record-position slider always shows (a41ca39).
- Removed: the phosphor strip, the spectrum strip and the spectrum header line. The spectrum's readouts are cards in
  the bottom row built like the scope's: Peak and Level per channel, RBW, and the waterfall's time span; the filter
  tag is no longer shown (a41ca39).
- Removed: Trace style and the 0.2.51 Display row from the acquisition menu, which holds acquisition only again
  (a41ca39).
- Changed: in the spectrum view T CURSOR, V CURSOR and MEASURES are empty slots; the right bar follows the mode
  (a41ca39).
- Changed: the warning line (overrange, no trigger, no channel, X-Y needs both channels) shows at the top middle of
  the plot in Normal and X-Y too, not only with Phosphor (a41ca39).
- Changed: the top bar chips CH1, CH2, ACQ and the trigger share one construction: a grey box with the coloured block
  over its left end, no notch (aaa0613).
- Settings sector: word 210 bit 3 holds the Phosphor switch, word 211 (0xC700) Grid and the spectrum's Display
  variant.

##### 0.2.55 - 2026-10-19 (protocol 1.16, unchanged)

Step 3 of the UX makeover (`docs/plans/ux-makeover.md` section 5; README section 5 "Settings").

- Changed: the Settings fold-out holds Screen brightness, Grid brightness, File message timeout (was "Notification
  confirmation"; the chip shows "tap" or "0.7 s"), Time and date (with a clock module), Baseline calibration (interim
  until Diagnostics has Calibrate) and Other settings, with contiguous 59 px hit areas (a4664ae, 66a3a70).
- Added: Other settings opens a full Settings screen: Display, Controls (file message timeout, cursors, auto setup),
  Files (screenshot stamp, reference traces at power-on), Clock (clock module, a time and date page), Start-up ("At
  power-on": Open firmware, Boot menu then open firmware, Boot menu then stock firmware) and Restore default settings
  behind a confirmation that says the calibration and the start-up choice are kept. DC shift trim sits there in an
  interim Calibration group until Diagnostics takes it (66a3a70).
- Removed: 1.00o5's Other settings menu with USB-Serial mode (the build forces CDC) and Dev mode (flag kept, back on
  the Diagnostics developer page later); FEL is no longer a start-up choice in the UI. The dev-mode exception to the
  boot-menu rule is gone (66a3a70).
- Changed: restoring default settings (and a settings sector that fails to load) no longer writes the boot-mode byte,
  and keeps USB in CDC mode (66a3a70).
- Changed: "Confirm to delete?" became the confirmation dialog: "Delete from the SD card?", Cancel left and Delete
  right in red, 160 x 44 px buttons 16 px apart (was NO / YES, 74 x 50 px, 11 px apart) (24743a7).

##### 0.2.54 - 2026-10-19 (protocol 1.16, unchanged)

Touch fix batch 1 (`docs/plans/touch-review.md` section c1; defects 1, 3, 4, 5, 8, 9, 10 and part of 19).

- Fixed: the CH1, CH2 and reference pointers at the left edge of the plot are drag handles. A drag that starts within
  a 44 px box around a pointer (x 0..43) moves it; the nearest switched-on pointer wins, a tie goes to the one drawn on
  top (CH1, CH2, ref1..ref8 draw in that order). A tap on a pointer does nothing (it used to change the time base).
  Pointers pinned at the top or bottom edge are grabbed where they are drawn (4bec0ff; geometry host-tested in
  test_touch_pick, 4a3753b).
- Fixed: the zero-line grab on the plot picks the nearest enabled channel (a disabled CH2 no longer blocks CH1; a tie
  goes to CH2), reads the touch-down point rather than the point after the first move, and no longer shifts the
  trigger point with the x component of a channel drag (4bec0ff).
- Fixed: dragging a channel moves the trigger level on it by the same amount, limited so both stay on the grid: the
  level keeps its voltage when the trace hits an edge. With the EXT trigger source the level no longer follows CH2
  (ca7372a).
- Fixed: the new auto setup with Invert on could put a trace position outside the grid (a wrapped subtraction or an
  unlimited addition) and loaded settings were not range-checked; both are limited to the drag range 6..396 now, so a
  channel can always be grabbed and the first drag no longer jumps (d94f09a).

##### 0.2.52 - 2026-10-19 (protocol 1.16, docs/protocol.md section 14 row 55)

- Added: GET_HEALTH (0x000A, answered in every context, also while a menu is open) reports the USB link state now
  (configured, suspended, not configured = no PC, high speed, port open), the CP15 control word (MMU and caches), the
  power-on count and operating time, how the previous power-on ended (settings saved at power-off or not), whether
  the settings changed since the last save, and a stored restart record (b830434).
- Added: the restart record (exception, PC, fault registers) is copied into the settings sector at the boot after a
  crash restart, so it survives a power cycle until it is cleared (GET_HEALTH flag 0x01) (b830434).
- Added: power-on count and operating minutes in spare settings words 224..255; the firmware writes sector 709 once
  per boot to keep them and the restart record (b830434).
- Added: every image carries an identity record at its end; SD_INFO flag 0x02 reads the version, git hash and commit
  time of the image the card boots (also for 0.2.47-0.2.51, and the version alone for older images) (b830434).
- Added: calibration provenance (firmware, FPGA word, uptime, power-on count and operating minutes at calibration;
  DS3231 time when fitted) after the calibration block in sector 708; GET_CAL is 356 bytes (b830434).
- Added: SAVE_REPORT (0x0504) writes `reports/report-<power-on>-<n>.txt` to the card with identity, counters, the
  decoded event log, the restart records and the calibration in words; the Diagnostics "Save report" button will
  call the same function (b830434).
- Added: PC_DEBUG builds restart from RAM on GET_HEALTH flag 0x80, to bench the stored restart record (c8f874b).

##### 0.2.51 - 2026-10-19 (protocol 1.15, unchanged)

The first step of the UX makeover (`docs/plans/ux-makeover.md` section 7 step 1 plus the measurement cards; rules in
`docs/ui-guidelines.md`; README section 5 "Screens").

- Changed: the main menu reads Scope, Spectrum analyser, Saved pictures, Saved waveforms, Settings, Diagnostics, USB
  drive, always all seven rows, with one contiguous 59 px hit area per row (04b6f2c). Phosphor display left the menu.
  The Spectrum analyser row is also offered in roll mode: it switches Roll off and says "Roll off for the spectrum"
  in the warning line; Scope does not switch Roll back on.
- Changed: the USB connection screen is "USB drive": three plain lines on what happens and an Exit button in place of
  the "Off USB" text; same behaviour (1027f90).
- Removed: the version string in the top bar; the diagnostics view keeps the identity (3c66d85).
- Changed: the phosphor view and X-Y mode are chosen in a Display row (Normal / Phosphor / X-Y) under the acquisition
  menu until the CTRL page's Display fold-out exists; X-Y left the System settings fold-out, whose Notification
  confirmation and RTC rows moved up one row (4d74f82). Phosphor drawing in X-Y is not offered until then.
- Removed: the "Scope" fields of the spectrum and phosphor strips and the spectrum strip's Auto field. In the spectrum
  view AUTO SET runs the spectrum's Auto, reads "Auto..." while it runs and cancels on a second tap (79b6b00, 7ff6c68).
- Changed: phosphor warnings sit at the top middle of the plot, as in the spectrum view (79b6b00).
- Changed: measurement cards keep Atlan's layout with the name in a chip built like the top bar chips (full card
  height, rounded outer left corners, no notch), names as scope makers spell them (Freq, Period, +Width, -Width,
  +Duty, -Duty instead of Freg, Cycle, Time+, Time-, Duty+, Duty-), four significant digits ("Freq 1.000kHz"), and
  "no period" instead of "xxx" for timing values without three crossings. A new unit shows Freq, Vpp and Vavg on each
  channel (2f1ab97; formatting and fit host-tested in test_ui, 33cc330).

##### 0.2.50 - 2026-10-19 (protocol 1.15; the fw-cal3 branch numbered it 1.14 / row 53, the merge renumbered it)

- Added: calibration v4, background tracking of the full-rate interleave mismatch. Every 8-bit 200 MSa/s record of a
  calibrated channel (UI or host) feeds a per-channel fit of core A - B = d + e x + q x^2 from neighbouring sample
  pairs on flat parts of the signal (edges and energy near fs/2 are rejected); d and e are applied symmetrically in
  the full-rate class (no per-sample cost, the mean of the cores and the filtered path unchanged), q is reported.
  A 1.7-code step falls under 0.1 code in about 37 s of 200 MSa/s use (7cfc7f7; maths and host test 260144d).
- Added: full-class common-mode tracking. A class probe (about 100 ms: gated, full-rate, gated conversions on the
  live input, front end untouched) runs per channel at most every 30 s while the scope or spectrum view runs with a
  quiet input and no host capture; the full-rate class (200 MSa/s and every filtered capture) is pulled back onto
  the stable gated zero (93087b2).
- Added: GET_CAL answers 288 bytes; bytes 84 and 92..107 report what the next readout applies, 256..287 the tracker
  and probe state (protocol row 54, 5f6bc0d). The diagnostics view shows "Track d .. e .. q .. age" and "Class cm
  .. age" per channel, grey until they ran (4cd60f7).

- Changed: the base calibration is one full-screen wizard (System settings > Baseline calibration), replacing the
  fold-out box and the separate gain prompt: step 1 zero (probes and USB unplugged, warns when a USB host is
  attached, progress per range, a tick or the reason per channel), step 2 gain one channel at a time with a level
  check first ("No signal on CH1: tip on the post?"), the CH2 gain measured at once when its probe is already on the
  post, step 3 a summary in plain words. Retry and Skip per step, Cancel at any step writes nothing, Done saves only
  what changed and shows the one success message. The trigger mode is restored after the calibration (it was left
  in Auto) and the channels' offsets are no longer zeroed. firmware/README.md section 6.4 (48e5737).

##### 0.2.49 - 2026-10-19 (protocol 1.14)

- Fixed: the scope no longer stays lost to the PC after a long idle. On 2026-10-19 (0.2.48) the host suspended the
  device 17 times over 1 h 40 min with the port closed, the device never saw a RESUME interrupt (it has not on any
  build), and the host finally stopped listing it until the cable was replugged. A suspend watch in the 1 ms timer
  interrupt (`pc_usbw.c`, host test `test_usbw`) now treats SOFs, an EP0 setup or an EP2 OUT packet while suspended
  as a resume (0.2.44 only logged the SOF case, from the main loop), and re-enumerates a device the host abandoned:
  D+ pull-up off for 1 s and on again (soft reconnect), after a host's retry storm went quiet for 10 s (doubling
  back-off) or 15 min into a suspend, once per enumeration and doubling up to 8 h until an application opens the
  port again (c20b657, 46d9817, 46f3db2, e77785c).
- Added: GET_LINK_STATS counters 60-61 (n = 62): resumes inferred without a RESUME interrupt, soft reconnects;
  event type 20 (soft disconnect: reason, back-off level, suspends, seconds suspended); type 3 a bits 6-5 = what
  ended an inferred resume. Protocol 1.14, section 14 row 53 (3b50641); mcp decodes them (f3763cc).
- Changed: the CDC interrupt handler handles SUSPEND before RESUME when both are pending (46d9817).
- Fixed (docs): the USB selective suspend powercfg GUID in docs/agent-measurement-guide.md and the fnirsi-scope
  skill was wrong (53bb50f7e206 instead of 53bb8f07e226), so the documented command never changed the setting
  (46e473f).

##### 0.2.48 - 2026-10-19 (protocol 1.13)

- Changed: the default acquisition Filter (new settings sectors and the DEFAULT button) is CIC2+FIR instead of CIC2, after the
  0x1535 alias bench (78-83 dB rejection with the FIR); on bitstreams without the FIR the setting acts as CIC2 (coordinator, pc_decim.h).

- Changed: the MMU is on, so the D-cache and the write buffer finally take effect (the C bit was set since 1.00o5 but
  does nothing with the MMU off). Flat 1:1 map: DDR and SRAM A write-back, the scanned framebuffer write-through,
  peripherals, boot ROM and the restart record strongly ordered. Caches are cleaned and switched off at every restart
  and before ENTER_FEL. `make gcc10-nommu` builds the same code with the MMU off (version suffix `-nommu`) for the A/B
  (8cdefda; table builder and host test d486c21; design docs/plans/mmu-dcache.md 6e36a89).
- Added: GET_LINK_STATS counters 58-59 (n = 60): fault status (DFSR / IFSR) and fault address (FAR) of the abort
  that caused the last restart (52fe65a).

##### 0.2.47 - 2026-10-19 (protocol 1.13, unchanged)

- Fixed: reproducible image. The same commit built in two directories (or main and a worktree) gave different
  images: WSL's git cannot read a worktree's Windows gitdir, so the hash was 00000000 and the build time the wall
  clock, both compiled into the code as constants, and GCC's different code for them shifted the whole layout. The
  identity is now data (build_id.c, linked last), the commit hash and the commit time (UTC) from git, the worktree
  gitdir is translated for WSL, and the source directory is mapped out of the debug info: the .bin and the .elf
  are identical across directories (473bd0b, 57d0d26). The identity line reads "git <hash> of <commit time>"
  (was "built <time>"). CI prints the image sha256.
- Fixed: with the decimation filter on, the 16-bit trigger level now goes through the readout's correction (the
  trigger channel's gain16 and corr16), so the trigger sits on the level line; it was about 1 % off at full rate
  (04619ca).
- Removed: UI features that were hidden, now removed in code: the channel-menu FFT switch (2731e52), the
  generator Wave / Ampl / Offset / Phase rows, sub-menus and state (55960cf), Long memory (3a5ffc6), trigger
  hold-off (5906fbe). Settings sector and waveform file slots stay (written 0). The generator's top-bar
  frequency text is always orange.
- Removed: the `PC_PROTOCOL=0` build (8770209), `make check-reference`, `make package` and the Atlan reference
  download in CI (`tools/make_release_sd_package.py build` makes SD packages) (0f84761), and the calibration v2
  `adc_cal` section of docs/protocol-vectors.json (f09e381).

##### 0.2.46 - 2026-10-19 (protocol 1.13)

- Added: digital phosphor view (main menu row 7 "Phosphor display"): the CH1 / CH2 traces are drawn from per-pixel
  hit counts of the recent records, graded by hit rate, in the normal scope view (grid, cursors, measurements and
  pointers unchanged). Strip under the grid: Persistence 0.2 s / 1 s / 5 s / Infinite, Palette Mono / Heat, Clear,
  Scope, and a wfm/s or warning field. XY mode supported. Settings in settings word 210 (15f15e0; map core and host
  test faca915, 04c60bc; design docs/plans/phosphor-design.md f46e1c5).
- Added: GET_STATUS byte 43 `display_mode` = 4 while the phosphor view is on; protocol 1.13, section 14 row 52
  (8be5f3a).

##### 0.2.45 - 2026-10-19

- Added: calibration data v3 with a gain per ADC core and clock class (c8f17bf). The base calibration
  now has a second step: with both probes on the calibration post, the generator holds the post low
  and then high, and the spans give each core's gain at full rate and gated. The gated mean stays the
  reference of the voltage calibration. 200 MSa/s, filtered (CIC / FIR) and legacy captures then read
  the same volts, and the A/B gain difference behind the full-rate fs/2 spur is corrected. The zero
  step also measures the offset slopes at full rate (c8f17bf).
- Changed: the readout multiplies each core by its gain (code = (raw x gain + offset + dither) >> 16),
  and the 16-bit path takes the full-class gain into its scale (c8f17bf). Same memory accesses per
  sample as 0.2.43.
- Changed: sector 708 block v3 (304 bytes), protocol 1.12, GET_CAL 256 bytes (docs/protocol.md
  section 14 row 51) (3aa3431, c8f17bf). v2 blocks of 0.2.43-0.2.44 are not read: run the base
  calibration again.
- Added: the gain step prompt after a passed zero step, gain failure reasons in the box, and gains,
  their range and lever in the diagnostics view (f5fdf72, c8f17bf).

Sections 0.2.8 to 0.2.44 were backfilled on 2026-10-19 from the git history, `firmware/AGENTS.md` (version
ladder, sections 9, 11, 18-22) and `docs/protocol.md` section 14. Dates are the commit date of the version
bump in the repository's local time (UTC+2); every bump below falls on 2026-10-18 in UTC as well. Where only
a handoff says something and no commit was found, the bullet says so.

##### 0.2.44 - 2026-10-18 (protocol 1.11)

- Added: support for FPGA bitstream 0x1535, the CIC compensation FIR (2e0cd10; protocol 1.11, section 14
  row 49). Caps bit 16, FPGA write 0x56, SET_DECIM flags bit 3 and GET_DECIM report the FIR. The acquisition
  Filter box on 0x1535 steps off, boxcar, boxcar+FIR, CIC2, CIC2+FIR, CIC3, CIC3+FIR, saved in settings word
  207 bit 5. The spectrum header tag shows the FIR only where it is active for that record. The FIR is active
  at 10 MSa/s and slower (N >= 16, N a multiple of 4). The bitstream was built and pinned (e2aec2e, 74fb8a3,
  bba392a) but not yet flashed, so the FIR path is host-tested only.
- Fixed: the spectrum view is no longer repainted over by the scope view's time base redraw, so the strip no
  longer flickers or gets overdrawn (9591d83). `scope_preset_values` now redraws the spectrum and returns, and
  the spectrum display has a re-entry guard.
- Changed: new settings default to the CIC2 filter (e09b25a). A saved settings word is kept, and the DEFAULT
  button restores CIC2.
- Changed: a USB suspend is now a state, not a link reset (45b9b9a; row 50, no protocol change). It no
  longer flushes TX/RX, clears DTR or drops the session. A RESUME ends it, and a bus reset or disconnect
  still resets the link. EnableSuspendM is cleared at enable. GET_LINK_STATS counter 10 no longer counts
  suspends. Event log types 1-4 carry the suspend state and durations, and the main loop logs a resume it
  infers from a moving frame number when no RESUME interrupt came. Why: on 0.2.43 Windows reported an error
  at the first write after about five minutes with the port closed. The bus ring showed suspend, bus reset,
  set-configuration, and the resume counter stayed 0 after 18 suspends (d562be9). Whether this cures that
  drop is not benched (handoff, firmware/AGENTS.md section 22).
- Fixed: the removed generator Wave row no longer takes touches on 0x1533 and later; the tap on the
  moved-up Freq row hit the Wave row's area (e0ee6f3). An audit of the generator, trigger, acquisition and
  channel menus found no other stale touch areas.
- Changed: the base calibration averages 64 full-rate conversions instead of 8, to average out the offset
  PWM ripple (3bfc892, merged in 5effb7d). The 0.2.43 calibration in sector 708 has the 8-conversion zeros,
  so recalibrate on 0.2.44 (docs/hardware-status.md).
- Bench: not benched as a whole at the time of the bump (firmware/AGENTS.md section 22). Loaded over FEL
  later that evening, census clean with inputs shorted (docs/hardware-status.md).

##### 0.2.43 - 2026-10-18 (protocol 1.10)

- Added: calibration data v2, the first per-core model (branch fw-cal, merged in b27c1ee; version bump
  80ab45d). The base calibration measures, per channel, hardware range and ADC core (A and B), the raw zero
  in two clock classes: full (ADCs at full rate, divider 0 and every filtered capture) and gated (the FPGA
  gates the encode clock for divider 1 and up, where the zero moves). It also measures the offset slope per
  core. Zeros are in 1/16 code, slopes Q16, stored as a CRC-32 block in sector 708 byte 128 and bound to
  the 709 PWM centres (e37487a, 29a9065, 6e0e1ee).
- Changed: the readout applies a per-core correction with a dithered fraction instead of one whole-code
  shift, without a division per sample (29a9065). The spectrum view's 16-bit path takes its zero from the
  same correction (7a254e9).
- Changed: GET_CAL grows to 248 bytes (protocol 1.10, section 14 row 48; 594752c, 218288d). Row 48 is
  superseded by calibration v3 in 0.2.45, and v2 blocks are no longer read.
- Added: the diagnostics screen shows the calibration data version, per-core zeros for both clock classes,
  noise, slopes and the correction in use, and says why a calibration failed (ab74d55). The base
  calibration saves after the channel settings are restored (a65d0b9). Nothing changes unless both
  channels pass.
- Bench: with shorted inputs the corrected core means read 127.94 / 127.87 at 1 MSa/s and 127.97 / 127.95 at
  10 kSa/s, so the zero model holds for legacy and filtered captures (d562be9, 2b8d7ab). A residual A/B
  difference that grows with the signal pointed at a per-core gain, which became v3 (81ee613).

##### 0.2.42 - 2026-10-18

- Changed: the spectrum view's Auto is a fixed procedure, independent of the current state (cebb982). It
  probes at 50 MSa/s with averaging, triggers at 50 % on the analysed channel, searches the period 10x slower
  per record until three periods fit, derives span and rate from the fundamental and the band top (RBW <= f0/4),
  confirms once and refines at most once.
- Changed: spectrum warnings state the consequence and the action. Units read MSa/s as in the top bar. The
  header no longer repeats the averaging (cebb982).
- Bench: loaded (f71fc3b). The owner's verdicts on Auto and the warnings were still open at the 0.2.44
  handoff (firmware/AGENTS.md section 20).

##### 0.2.41 - 2026-10-18

- Added: auto trigger mode in the firmware (0fd6a9c; protocol section 7.5). The FPGA's auto time-out counts
  samples and its trigger flag keeps watching after the stop, so at fast rates auto records came back flat
  but flagged as triggered. On Atlan bitstreams auto captures, UI and host, now arm in normal mode. After
  max(100 ms, two record lengths) the firmware writes 0x1A = 0 and reports the record untriggered. Calibration
  and auto setup keep the FPGA's own auto.
- Changed: the spectrum view drops an occasional untriggered record and warns on persistent ones. Zoom in
  steps the rate down when the span is at most fs/16 (0fd6a9c).
- Bench: the 0.2.40 problem case (2 of 6 flat "triggered" records at 10 MS/s) was fixed and verified (39eee13).

##### 0.2.40 - 2026-10-18

- Added: spectrum Average field: Off, 4, 16, 64 captures or Max hold, default 4 (e595a0f). It is an exponential
  dB average applied before drawing and in READ_SPECTRUM (flags bits 4-6), restarted when a bin's meaning
  changes. Averaging removed the window-leakage "wagging tail" of the CIC3 floor (20fe481).
- Changed: the spectrum header is one line with the peak per channel, RBW, Avg and the filter tag. Warnings
  (overrange, no anti-alias filter, stopped) are centred over the plot only while they apply. The acquisition
  menu shows only the "Roll mode" label, coloured by state (e595a0f).

##### 0.2.39 - 2026-10-18

- Changed: in the spectrum view the span drives the time base (11b1729). Zooming out past the whole axis
  steps the time base to the next faster rate, up to fs/2 = 25 MHz. Zooming in past 64 bins steps to the next
  slower rate and keeps the centre. The view waits for a capture at the new rate. Auto measures at 50 MS/s and
  picks the slowest rate whose fs/2 holds 1.25 times the band's top.
- Added: the spectrum FFT length, window, scale, reference level and averaging persist in settings words
  208 and 209. The display mode itself does not persist (11b1729).
- Changed: with the decimation filter on, the header shows a short "CIC3" tag instead of the N text (11b1729).

##### 0.2.38 - 2026-10-18

- Added: the pass time (the last main-loop pass before the menu opened) is shown under the acquisition menu's
  Memory header, so the cost of a memory depth is visible where it is chosen (6ce82d9).

##### 0.2.37 - 2026-10-18

- Changed: the dB conversion of the spectrum view is ARM assembly, 3 uncached accesses per bin instead of
  about 9, byte-identical to the C path under qemu (0f3e743). The handoff gives 4096 points as 10.96 ms run
  plus 1.44 ms dB in DDR and 2048 points as 2.30 ms in SRAM (firmware/AGENTS.md section 20; commit not
  identified).

##### 0.2.36 - 2026-10-18

- Changed: the spectrum axis is capped at 25 MHz (or fs/2), since the front end rolls off near 30 MHz (owner,
  8e1a946). READ_SPECTRUM still returns every bin.

##### 0.2.35 - 2026-10-18

- Changed: spectrum gestures on the plot. A short tap left or right of centre zooms the span out or in, and a
  drag pans the start frequency, with the scope view's thresholds (36149d1). The Span and Start fields give
  way to Auto and Reset. The FFT length is capped at 4096, default 2048.
- Changed: the density view keeps a count and the last-hit capture index per cell and decays at hit and
  draw time, with an intensity ramp (black, dark blue, red, yellow, white) and a rare / frequent legend. No
  fading pass sweeps the screen any more, which removes the visible band (36149d1).

##### 0.2.34 - 2026-10-18

- Changed: with the 0x1534 decimation filter on, the spectrum view transforms the filter's 16-bit records
  (`fx_fft_run_u16`, host-tested to N = 8192) at the rate 200 MHz / N and names the filter instead of the
  aliasing warning (1a9a773). READ_SPECTRUM flags bit 1 and bits 2-3 say which record and filter order.
  On 0x1533 and earlier it behaves as 0.2.33.

##### 0.2.33 - 2026-10-18

- Changed: the spectrum view runs FFTs up to 2048 points from on-chip SRAM A at 0x1000, the same space
  FFT_BENCH borrows (d125a41). On 0.2.31, 2048 points took 2.3 ms in SRAM against 4.9 ms in DDR.
- Bench: the waterfall of 0.2.32 was accepted on this build (e396c3b).

##### 0.2.32 - 2026-10-18

- Added: a View field in the spectrum screen switches between Spectrum, Waterfall and Density (83aa5b5).
  Waterfall draws one RGB565 row per new capture, newest at the top, with a legend and time span. Density
  counts hits along each spectrum line. Histories clear when the axes change and say so in STOP.
  GET_STATUS byte 43 `display_mode` reports 2 or 3. The trace area is cleared with memset bursts.

##### 0.2.31 - 2026-10-18

- Changed: the FFT hot loops (load and first stage, stages, split) are ARM assembly with everything in
  registers and LDRD/STRD/STM pairs, from a per-plan twiddle table (0930c72). Each has a C twin, and
  `make test-arm` runs the GCC 10 build under qemu-arm against numpy and compares byte for byte. The motive
  was the roughly 90 cycles per data access measured with the MMU and D-cache off. FFT_BENCH ran 2.2 to 2.5
  times faster, 4096 points in 10.9 ms (81ff205, firmware/AGENTS.md section 8).
- Bench: clean on FPGA 0x1533, and the owner accepted the spectrum view (f6d4b26).

##### 0.2.30 - 2026-10-18 (protocol 1.9)

Version 0.2.29 was never set in a commit: the version string went from 0.2.28 to 0.2.30 when the decimation
branch merged (a45e500). Protocol 1.8 has no row in `docs/protocol.md` section 14 and no commit that set it
was found (commit not identified).

- Added: decimation filter support for FPGA bitstream 0x1534 (b770356; protocol 1.9, section 14 row 47,
  bitstream built in 6d4c8ad). The FPGA offers a boxcar, CIC2 or CIC3 filter in front of the sample memory,
  with 16-bit samples (writes 0x53-0x55, read 0x29), caps bit 15. New commands GET_DECIM and SET_DECIM. The
  UI gets an acquisition **Filter** setting (off, boxcar, CIC2, CIC3), saved in settings word 207 and shown
  only on 0x1534 and later. It applies to UI acquisitions and host ARM. Calibration and auto setup stay
  legacy. Memory depth with the filter on is at most 8190 samples.
- Changed: the readout converts the 16-bit samples into the 8-bit trace domain, so the screen, the
  measurements and the software trigger work unchanged. READ_TRACE can serve the raw 16-bit buffer. The
  EXT trigger latency is compensated by a shift of pretrigger words (b770356).
- Docs: the protocol row and vectors (5702f7a), README and AGENTS sections (66bd6b4).
- Bench: merged unbenched (180d152). The bitstream was flashed later that evening, and the decimation bench
  (spur gone, alias rejection, noise) ran on 0.2.34 (1eb9800, fbab588, 7eaac49).

##### 0.2.28 - 2026-10-18 (protocol 1.7)

- Added: the on-scope spectrum view, main menu row 6 "Spectrum analyzer", hidden in roll mode (e6a7c4c;
  number formatting in bed2dd4). It switches the trace area to the spectrum of each new capture, UI or host:
  a fixed-point FFT of CH1, CH2 or both, levels in dBV from the calibration chain, peak readout, RBW and
  sample rate, and a tap strip for FFT length, window, dB/div, reference level, span, start and the way
  back. It is a display mode, not a modal menu, so the protocol, RUN/STOP and the top bar keep working.
- Added: READ_SPECTRUM 0x020A and GET_STATUS byte 43 `display_mode` (protocol 1.7, section 14 row 45;
  host side 7f364a8).
- Bench: the owner confirmed it works, with harmonics within 0.4 dB of theory (99f3ccb, firmware/AGENTS.md
  section 8).

##### 0.2.27 - 2026-10-18 (protocol 1.6)

- Added: FFT_BENCH 0x0F02 (efc5170; protocol 1.6, section 14 row 44). It times the on-scope FFT on the
  CH1 trace buffer for N = 1024 to 16384 in DDR and in SRAM A. The fixed-point FFT core `fx_fft.c` came in
  6edb719, host-tested against numpy. The first bench measured 4096 points in 24.3 ms in DDR (firmware/AGENTS.md
  section 8).
- Bench: clean, and the 0.2.26 channel menus were accepted (7e056a6).

##### 0.2.26 - 2026-10-18

- Changed: the channel menu's dead FFT switch is hidden, and Invert, Coupling and V/A move up one row
  (bf0651b). 1.00o5's "Open FFT" stored a flag and drew nothing.

##### 0.2.25 - 2026-10-18

- Fixed: the USB PHY tuning writes now reach the PHY (85a113d). 1.00o5 wrote the RES45 calibration, TX
  amplitude and disconnect threshold to 0x01C13410, the PHYCTL offset of later Allwinner chips. On the
  F1C100s PHYCTL is 0x01C13404 (Linux phy-sun4i-usb and suniv-f1c100s.dtsi). Every earlier image therefore
  ran the PHY at its defaults. This is the fix for the day-long USB drop: cold boots from the card lost the
  EP2 IN pipe within minutes on 0.2.20, 0.2.21 and 0.2.23.
- Added: event type 19, the post-init USB state with the PHY tuning read back (85a113d).
- Bench: FEL load clean (300 x 64 KiB, 0 failed), and the PHY read-back matches the written values (93346b4).
  A cold boot from the card matched the FEL state (ddced9f). A 30-minute cold-boot capture soak ran 35,728
  requests with no failure, drop or restart (02cd58b). 0.2.25 stayed on the SD card for the rest of the
  evening.

##### 0.2.24 - 2026-10-18

- Added: GET_EVENT_LOG appends a 16-entry ring of bus-level events (types 1-4, 7, 8, 12, 13, 15-18), so EP0
  setups and DTR edges cannot evict them (7e5a2e3; section 14 row 42). After four bench runs the 128-entry
  log had held only 107 EP0 setups and 21 DTR edges.
- Changed: an EP0 setup identical to the last logged one is logged at most once per second, since pyserial
  repeats GET_LINE_CODING about five times per open. Counter 39 still counts all (7e5a2e3).

##### 0.2.23 - 2026-10-18

- Added: after every TX abort the firmware logs the EP2 IN state: event type 17 (POWER, TXCSR) and type 18
  (EP2 TX interrupt enabled / ZLP pending, frame number) (25e90fc; row 42). They tell "host stopped taking IN
  data" from "device stopped loading".
- Bench: replug test clean (400 x 64 KiB) (e031838). A cold boot with the cable in caught one TX abort with
  the new diagnostics (72fc79e).

##### 0.2.22 - 2026-10-18

- Changed: `usb_device_init` asserts the USB OTG bus reset and the PHY reset for 1 ms before 1.00o5 releases
  them, and logs the controller state it found as five event type 16 entries (7b6d855; section 14 row 43).
  Up to 0.2.21 the resets were only released, so an SD boot configured whatever the bootloader left.
- Bench: FEL bench clean (1b2850d). The cold-boot failure was not fixed yet (cure in 0.2.25).

##### 0.2.21 - 2026-10-18

- Removed: the USB timer-tick fallback (1a893a9). The 0.2.20 bench and a 30-minute soak showed counter 47 = 0
  and counter 57 = 2176: 1.00o5's interrupt dispatcher never lost a USB interrupt, and the fallback had only
  raced the real interrupt. Counters 47 and 57 stay as retired slots that read 0 (n stays 58), event type 14
  is no longer emitted, and the `-nofb` build target is gone. The 2 ms RX sweep, the TX pump kick, the event
  log, the snapshot and the restart record stay (section 14 rows 38 and 42).
- Changed: a host test checks that the ISR and BUSY polls make no FPGA bus access (6007bb0).
- Bench: on FPGA 0x1533, the FEL load was clean over 4 passes, but a cold boot from the card lost EP2 IN
  within two minutes (d69552c, b74974e). The cause was found in 0.2.25.

##### 0.2.20 - 2026-10-18

- Changed: the tick fallback serves only an endpoint state seen on two consecutive ticks, skips any tick at
  which the USB interrupt is pending, and counts those ticks as races in GET_LINK_STATS counter 57, so
  n = 58 (7f1c0c0; rows 38 and 42; counter named on the host in 929ef53). A `-nofb` build was also made.
- Bench: counter 47 = 0 and counter 57 = 59 in about 90 s. The "lost interrupts" of 0.2.12-0.2.19 were
  races with the real ISR (ac9a5da, e9c9bb1). The 30-minute soak was clean and 0.2.20 was persisted to the
  card (d7cf366).

##### 0.2.19 - 2026-10-18

- Added: the restart record. `_reset` stores LR, SP and CPSR at 0x81A00000, and the undefined, SWI, prefetch
  abort, data abort, reserved and FIQ vectors store their type and registers and then restart instead of
  spinning (55d5c5b). A restart is counted at boot, logged as event type 15, and shown in GET_LINK_STATS
  counters 49-56 (n = 57). ENTER_FEL clears the record. This was built to diagnose the one self-restart seen
  on 0.2.16.
- Added: `make gcc10-nofb` builds an A/B image `0.2.19-nofb` without the USB tick fallback (02288b8). The
  switch was removed in 0.2.21.
- Bench: the A/B pair ran 8 clean passes and a capture soak (04322c3). The 0.2.19 soak was clean (ac9a5da).
  The 0.2.16 restart was not reproduced (handoff, firmware/AGENTS.md section 9).

##### 0.2.18 - 2026-10-18

- Changed: the event-log reset snapshot is re-armed only when GET_EVENT_LOG is sent with request flag bit 0
  (50c9802). Before, every read re-armed it, so a host that reads the log at session open threw the
  evidence away. Other flag bits answer E_BAD_ARG.
- Bench: built and host-tested, not benched alone.

##### 0.2.17 - 2026-10-18

- Changed: quiet boot. Without `scope.bmp` on the card the boot no longer shows a "Failed to open file" box
  for 700 ms; it probes for the file silently and goes on (0c13045). With the file it behaves as 1.00o5.
- Added: GET_LINK_STATS counter 48 = milliseconds spent in that step + 1, so n = 49 (0c13045).
- Bench: owner verdict pending at the time (firmware/AGENTS.md section 8).

##### 0.2.16 - 2026-10-18

- Fixed: the USB tick fallback ran the whole CDC handler for the SOF flag, 300-500 times a second (079f648).
  The SOF flag latches every frame with its interrupt disabled. The 1.00o5 handler is split into an entry and
  a body, and the tick runs the body only for a flag other than SOF.
- Bench: 300 x 64 KiB clean, against one loss in 100 on 0.2.12 and 0.2.14. Under repeated bench traffic the
  device restarted itself once (uptime reset, version unchanged), so the lead went back to 0.2.11 (558b347).
  No reproduction is recorded.

##### 0.2.15 - 2026-10-18

- Changed: the event log ignores SOF for counter 47 and event type 14, logs type 14 at most once per 100 ms,
  grows to 128 entries and appends a frozen snapshot of the 16 events before the first bus reset
  (c4989e5; section 14 row 42). On the 0.2.12 soak the 64-entry ring had held only type 14 events at about
  1000 a second and lost everything before the reset.
- Bench: superseded by 0.2.16 before it was benched, not pinned.

##### 0.2.14 - 2026-10-18

- Changed: the tick fallback serves latched USB flags only after two consecutive ticks without a real USB
  interrupt (d6a6b37). On 0.2.12 the tick had won the dispatch against the real IRQ during traffic, so
  counter 47 (46,033 in 3 minutes) measured that race.
- Docs: EXT trigger ground note. The probe ground sits about 1.24 V above the scope's USB ground, so a
  source on the probe ground reads a low level 1.24 V high; use a series LED and the rising edge (d6a6b37,
  28126aa).
- Bench: counter 47 = 11.8k in 2 minutes because SOF defeats the gate, and 1 in 100 64 KiB responses lost
  (c0614c4). Fixed in 0.2.16.

##### 0.2.13 - 2026-10-18

- Changed: System settings without a DS3231 hide the Time & Date row, and the box is one 59 px row shorter
  (7ebda04). The 0.2.6 mask for that row is gone.
- Fixed: the battery indicator no longer flaps its last green column (7ebda04). The protocol build averages
  the level (1/8 per pass) and, while charging, changes the shown level only when the average moves 1.25
  steps away. Off the charger the 1.00o5 drop-only rule applies to the average.
- Bench: not benched alone, owner verdicts pending at the time (firmware/AGENTS.md section 8).

##### 0.2.12 - 2026-10-18 (protocol 1.5)

- Added: GET_EVENT_LOG 0x0009, the last 64 USB and link events with millisecond timestamps (bus resets,
  suspends, resumes, disconnects, EP0 setups, SET_CONFIGURATION, CLEAR_FEATURE, DTR, RX stall and release,
  TX flush and abort) (e797f25; protocol 1.5, section 14 row 42), answered from any context.
- Added: the 1 ms timer poll also runs the CDC interrupt handler, a fallback for a USB interrupt thought
  lost (e797f25). GET_LINK_STATS counter 47 counts the polls that found flags (n = 48). It was added
  because Windows dropped the device three times (idle with the port closed on 0.2.2, during an SD write on
  0.2.3, during 10 Hz status polling on 0.2.11), each time after one host port reset. Removed in 0.2.21.
- Bench: counter 47 = 46,033 in 3 minutes (a race with the real ISR) and 2 drops in the soak (2140216,
  c0614c4). The "restart" first attributed to this build was withdrawn by the lead (e9c9bb1).

##### 0.2.11 - 2026-10-18

- Fixed: a request sent right after the port is opened is no longer dropped without an answer (1594918).
  The DTR 0 to 1 edge was handled only in the main poll, after the 1 ms timer poll had parsed the host's first
  request, so the DTR-up handling reset the parser and discarded it. Link events are now taken at the start
  of every poll, before new bytes are parsed. The bug dated from 0.1.1.
- Bench: accepted, census clean and 20 of 20 open-then-request (be4d51d, 7a51822). Persisted to the SD card
  in 5.7 s (01fd27f). One USB drop was seen during 10 Hz status polling (57e8018). A clean 30-minute baseline
  soak followed (8a946e6).

##### 0.2.10 - 2026-10-18

- Fixed: the MCP chip no longer flickers now and then while the main loop runs (6d4adfe). It is rendered
  once into a 38x17 pixel array and drawn as one blit of final pixel values, and the clock slot is cleared
  only when the chip goes on or off.
- Changed: the acquisition menu's "ACQ / Long mode" box reads "Roll mode on/off", green when the long time
  base is on, because Atlan's label named the mode a tap switches to and looked dead (6d4adfe).
- Bench: loaded (ba884cd).

##### 0.2.9 - 2026-10-18 (protocol 1.4)

- Added: external trigger on the calibration pin for FPGA bitstream 0x1533 (bebf901; protocol 1.4, section 14
  row 41; bitstream and testbench 526c969, 4601dec). SET_TRIGGER source 2 = EXT, caps bit 3, and GET_STATUS
  byte 42 `ext_flags` with the live level, generator state and edge seen since arm. GET_CAPTURE_INFO flags bit 5
  says an EXT edge was seen. The AL3 family is decoded as 0x1530 to 0x153F from 0x1532 up.
- Changed: selecting EXT switches the generator off, since both use the same pin, and SET_GEN enable while
  the source is EXT answers E_STATE. The UI's EXT button appears only with the cap. The software trigger
  refinement is skipped for EXT (bebf901).
- Bench: loaded before the 0x1533 bitstream existed on the unit (b143db3). The 0x1533 bitstream was flashed later
  that day (76ea6b0) and EXT worked in a loopback test (b45734c).

##### 0.2.8 - 2026-10-18

- Changed: the generator menu is compacted to three rows (Power, Freq, Duty) and the trigger menu to five,
  removing the gaps that the 0.2.6 masks left (0ff64c6). The menu heights, screen save and restore and
  touch bounds follow. The 0.2.6 masks for those rows are gone.
- Bench: loaded; the first request after the FEL load timed out, which was the dropped-request bug fixed in
  0.2.11 (b143db3, 1594918).

##### 0.2.7 - 2026-10-18

- Changed: SD_STAGE is served from the 1 ms timer poll instead of one request per UI pass (d88e9ea).
  On 0.2.3 a 64 KiB stage took about 5.8 s.
- Added: six RX back-pressure counters in GET_LINK_STATS, 47 counters in all (d88e9ea).
- Added: our version is shown on the main screen, the restore screen and the diagnostics screen
  (d88e9ea). The diagnostics screen also shows an identity line with fw, protocol, base, git hash and
  build time.
- Fixed: the MCP chip is part of the top-bar redraw, so it no longer blinks off (d88e9ea).
- Changed: the diagnostics temperature is shown only when a DS3231 answered at boot (d88e9ea).
- Docs: the 1.5 s startup gap is the boot splash (0aea00f).

##### 0.2.6 - 2026-10-18

- Changed: the UI hides what the hardware cannot do (68f7868). This covers the generator Wave, Ampl,
  Offset and Phase rows (there is no DAC), and memory depths above the bitstream's maximum. Long memory,
  the EXT trigger and hold-off are hidden too. Time & Date is hidden when no DS3231 answers.
- Changed: saved settings are fixed up at boot to match (68f7868).
- Bench: census clean on 0.2.6. Visual check of the hidden items is pending (4db7576).

##### 0.2.5 - 2026-10-18

- Fixed: EP2 OUT is unmasked again after a USB suspend, reset or disconnect (5086f7d). RX used to fall
  back to the 2 ms poll sweep after a resume.
- Added: six USB device event counters in GET_LINK_STATS (5086f7d). They count bus resets, suspends,
  resumes, disconnects, EP0 setups and malformed EP0 setups.
- Bench: the idle USB fault seen on 0.2.2 was not reproduced (0ddd08c).

##### 0.2.4 - 2026-10-18

- Added: first-pass stage marks in GET_LINK_STATS, counters 31-34 (b05cdbd). They showed that the 1.5 s
  startup delay is in the init path, not in the first UI pass (5ee4533).

##### 0.2.3 - 2026-10-18

- Changed: the MCP chip sits above RUN/STOP and stays steady (baee5b5).
- Fixed: SET_TIMEBASE applies in one step, without flicker through intermediate values (baee5b5).

##### 0.2.2 - 2026-10-18

- Added: SD sector commands SD_INFO, SD_READ_SECTORS, SD_STAGE and SD_WRITE_SECTORS (0d4d9bb). Writes
  are limited to a window below the first partition. Sectors 16-79 and 708-710 need explicit flags.
- Added: first-pass startup counters (0d4d9bb).
- Bench: the first persist of 0.2.3 to sector 750 failed mid-write and the second succeeded (a7fcf11).

##### 0.2.1 - 2026-10-18

- Fixed: READ_TRACE clips a count past the end of the trace (d9e1ac6).

##### 0.2.0 - 2026-10-18

- Added: protocol 1.3, shared control with the UI (d77298f). There is no LOCAL/REMOTE and no lock.
  It brings settings_seq, RUN/STOP/SINGLE, host single captures shown on screen and the MCP chip.
- Bench: collaborative mode was accepted interactively on 0.2.1 (ecfd226).

##### 0.1.7 - 2026-10-18

- Changed: wrap-safe RX ring helpers, with an all-phase ring test (5de512e).
- Bench: first image persisted to the SD card and booted after a power cycle (9164b18, 30e8958).

##### 0.1.6 - 2026-10-18

- Fixed: each OUT packet is read in one FIFO access run (697e1f6). This fixed request corruption at the
  2 KiB RX ring wrap. A census of 2000 PINGs and 100 x 64 KiB had no errors (3c7b623).

##### 0.1.5 - 2026-10-18

- Added: request-corruption diagnostics GET_BAD_FRAME, the `PC_FIFO_MAP` alternative layout (`-m1`
  builds) and a census mode in `bench_link.py` (c31bd01).

##### 0.1.4 - 2026-10-18

- Added: protocol 1.2 GET_LINK_STATS counters and an RX sweep for lost USB interrupts (aabe64a).

##### 0.1.3 - 2026-10-18

- Fixed: the CDC FIFOs no longer overlap the fixed EP0 FIFO at bytes 0-63 (d0ae338).

##### 0.1.2 - 2026-10-18

- Changed: safe requests are answered from the 1 ms timer IRQ, so PING takes about 1 ms instead of
  about 45 ms (afaee38, e3c5bf8).
- Fixed: EP2 is flushed on a bus reset (afaee38).

##### 0.1.1 - 2026-10-18

- Fixed: CDC FIFO layout inside the 2 KiB FIFO RAM (5a8432b). Large responses had stalled and 64 KiB
  failed on Windows.
- Added: TX recovery, ENTER_FEL and protocol 1.1 main-loop pass times in GET_STATUS (5a8432b).

##### 0.1.0 - 2026-10-18

- Added: the USB control protocol, with frame layer, command layer behind a hardware abstraction layer,
  CDC transport and shared test vectors (9ffd7ba, c5f41c8, 4aa239c). It is enabled by default (193e447).
- Added: Atlan4 v1.00o5 scope source with a plain Makefile and a byte-identical reference build
  (2633b3f).
- Bench: enumeration, identify, REMOTE, readout, front end, timebase, trigger and generator checks
  passed on hardware (0b9c783, a7579d5, a4577f3, f7bd2bf, f9f9349).

#### Host library and MCP server (`mcp/`, package version 0.1.0)

- 2026-11-06 (mcp-battery): **`fnirsi1013d-battery`**, the hardware battery as a tool: it drives the MCP server over
  stdio as an agent does, in named groups, judges every step against an explicit expectation (PASS / FAIL / SKIP,
  `battery.json`, a pasteable `battery.md`, exit 1 on a FAIL), runs on the simulator with `--sim` (a pytest smoke test)
  and is a release step (docs/releasing.md section 4) (ef59c5e). The findings of the 2026-11-06 battery on the unit
  (2922bf9): `scope_capture_and_fft` and `scope_dvm` no longer label a record with the UI's rate after a record-length
  change (fw 0.2.105's GET_TIMEBASE drops a raw divider when the UI's time/div snaps; the host checks it against
  GET_DECIM's divider); a trace without a real period reports no frequency but a `frequency_reason`; `scope_counter`
  skips the first gate after a configuration (it may hold the old source or duty); `scope_sweep` skips the GET_GEN
  poll when SET_GEN's answer says taken, and its documentation states the measured pace (34 ms per step, main-loop
  requests) instead of 2,000 steps / s; the loopback self-test triggers at the measured mid of the post's square and
  says CH1 must be on the post when nothing triggers; docs/mcp-tools.md names the measure item `delay`.

- 2026-10-21 (fw-cruft, protocol 1.27 row 67): READ_LIVE / LIVE_READ removed (`Cmd.READ_LIVE`, `Caps.LIVE_READ`,
  `ReadLiveReq`, `Scope.read_live`; `P.RETIRED_CMDS`: the simulator answers 0x0206 E_UNSUPPORTED as the firmware does)
  (1777a67); the 0x53 swap / falling-edge flags removed (`DECIM_SWAP`, `DECIM_NEG_A` / `_B`, `DecimConfig.flags`,
  `SetDecimReq.SWAP` / `NEG_A` / `NEG_B`, the decimation result's "flags" list; the simulator drops SET_DECIM flags
  bits 0..2) (eea44e1).
- 2026-10-21 (mcp-d6, protocol 1.27 / FPGA 0x153D / fw 0.2.105, docs/plans/fpga-0x153c.md item D6; simulator only):
  the host side of the 0x153D generation, byte-exact with fw-d4's logger and fw-d5's generator vectors.
  **The generator is a fractional square**: SET_GEN's raw modes are P16 / H16 (the period and high part in 1/65536 of
  a 5 ns clock), GET_GEN 40 bytes with the square's status (`pending`: a change not yet taken), gen_clock 200 MHz, caps
  bit 1 renamed GENERATOR; `scope_generator` reports the exact frequency, the period in clocks and P16 / H16 (3fea867,
  1c5715f, 2f940e9). **Bode on P = 4 M**: `bode.py` plans an integer period of 5 ns clocks (four times finer, even P above 4095
  at N = 16), records always coherent; `docs/bode-plan-vectors.json` version 2 (`period`), byte-identical with the
  firmware's; thru files version 2 (a version 1 file is refused: measure the thru again) (3fea867). **New tools**:
  `scope_log` / `scope_log_status` / `scope_log_stop` (the streaming logger at the 500 / 250 / 125 kS/s tiers into
  raw files plus `log.json`, `logfile.load_log`, a summary for `scope_report`), `scope_sweep` (a host-stepped
  chirp, about 2,000 steps/s), report kind `log` (1c5715f). The pulse-pattern tool, the `pattern` trigger source and
  their simulator models were removed with the owner's cut of the 0x153D pattern generator (2f940e9). Simulator: the
  square with the pending handshake, the logger with `--log-stall` / `--log-ring` (3fea867, 6a69b9e, 2f940e9). The
  self-test's fast square is 200 MHz / 201 (an even period puts every edge at one ADC core). 9 host vectors (bb2c107,
  2f940e9).

- 2026-10-21 (mcp-c8b): the host matches fw 0.2.104. `scope_counter`'s level follows the trigger level as the
  firmware does at boot (a volts level pins it, `level='trigger'` follows again, `level_follows_trigger` in the
  result); `Scope.read_counter` no longer pins the level it read back on a gate or source change (7360b62). Peak
  detect: at divider 0 and over 8190 samples nothing is written (shift byte 0x00), the FIR request is dropped, the
  settle is the firmware's; filter 4 with the FIR bit is refused as the firmware refuses it and `set_decim('peak')`
  never sends it; the simulator's midpoint trace uses the full clock class (717ca16, 6fbd0ff). README: 35 tools in
  the default profile (6a59730).
- 2026-10-21 (mcp-c8, protocol 1.26 / FPGA 0x153C / fw 0.2.104, docs/plans/fpga-0x153c.md item C8): the host side
  of the 0x153C generation. Trigger types (SET_TRIGGER2, byte-exact with fw-c5: `scope_set_trigger` gains `type`
  edge / pulse_width / nth_edge / timeout, `polarity`, `width`, `longer`, `n`, `idle` in seconds converted to
  trigger-stream samples, `hold_off` in 5 ns steps; runt / window refused with the 0x153E hint), GET_TRIGGER 52 /
  GET_STATUS 52 (`trigger_status`) / GET_CAPTURE_INFO 112 bytes; peak detect from the contract (SET_DECIM 4,
  READ_RAW layout 3, GET_CAPTURE_INFO 79 bit 1: `scope_capture(peak=true)`, `scope_set_decimation('peak')`, min /
  max envelopes in the results and the `.npz`, averaging refused while on); the hardware counter from the contract
  (GET_COUNTER 0x0213: `scope_counter`, tier 0 reading / tier 1 configuring, frequency, period, width, duty, min /
  max with the gate and the resolution statement); report kinds `peak` and `counter`; the simulator's qualifier,
  hold-off, peak and counter models; 16 host vectors; the fw-one leftovers (`Profile.mismatch_caveat()` in
  `scope_info` / `scope_profile` / every tool's caveats, the stock-variant texts gone, `ui_averaging` off / mcu /
  hardware with `ui_averaging_records` for both, the EXT refusal names caps EXT_TRIGGER). The firmware's C6 / C7
  must match the peak and counter bytes (docs/mcp-tools.md names them).
- 2026-10-20 (mcp-soft): four host-side data tools (docs/mcp-tools.md 4.3b): `scope_decode` (UART with
  auto-baud, SPI, I2C; from a saved capture, the last capture, the scope's latest or a fresh one; frames with times,
  errors, a preview, the samples-per-bit caveats; `fnirsi1013d.decode`, 64f23f4, 19d6eea), `scope_mask_test` (a
  tolerance band around a reference capture or a stored mask, n captures pass / fail with the first failing sample;
  `analysis.mask_envelope` / `mask_check`), `scope_export_csv` (any saved result as CSV with a `#` header;
  `fnirsi1013d.export`) and `scope_dvm` (DC, AC RMS, true RMS, min / max / Vpp, dominant frequency over n captures or
  a duration, with a resolution statement from the measured noise; `analysis.dvm_summary` / `dvm_resolution`).
  `scope_report` plots the three new kinds. The simulator gained the serial signals `uart`, `spi_clk` / `spi_data`,
  `i2c_scl` / `i2c_sda` (`text=` message; 14503d6). Measured on the simulator: UART decodes down to 2.5 samples per
  bit, SPI 3 per clock period, I2C 8 per SCL period.

- 2026-10-20 (fw-sd): `fnirsi1013d-flash --persist` says which limit an image does not fit: the card's partition (its
  start, the start needed, 16384 recommended, how to recreate it), a running firmware with the old 2048 window (load
  0.2.101 first) or the 16384 cap (`sdcard.image_fit_problem`, `protocol.SD_WINDOW_LIMIT`); the simulator's card models
  the cap and the firmware's new texts (a7c5727).

- 2026-10-20 (mcp-gen7): the server closes the serial port (or the simulator's tcp link) after 30 s without a tool call
  (`FNIRSI_MCP_IDLE_CLOSE_S`, 0 = hold) and reconnects on the next call, so the coordinator's scripts and `fnirsi1013d-flash`
  can use the port between calls (275e273); the Bode runner retakes a flat or toneless record once and flags a dead CH1
  point instead of dividing by zero (070a504); READ_BODE reason 8 text names both causes, the simulator gains reason 8
  (`SimConfig.bode_readout_fault`), the flat-record hook (`Device.flat_next`) and the fw 0.2.71 header rule (104913a);
  docs/mcp-tools.md lists the idle variables and `scope_event_log`'s `fpga_trace` (b305982).

- Added: `CAPF_REPEAT` (GET_HEALTH 106 bit 5, fw 0.2.81): `describe_capture` reports `flagged_repeatedly` and says to
  run the calibration wizard (3f47d78).

- Added: protocol 1.24 (fw 0.2.79, FPGA 0x153A capture stages): `Caps.CAPTURE_STAGES`, `Features.CAPTURE_STAGES`,
  `HealthResp` layout 2 (124 bytes: `cap_*`, `has_capture`, `describe_capture`), `CalResp` 364 bytes (the stored
  stages, `describe_capture`), `pack_cap_trailer` / `parse_cap_trailer`, `cap_stages_text`, event 23 in words,
  `DECIM_HAS_CAPSTAGES` (the 0x153A EXT shifts), simulator variant `al3c`; `scope_health` and
  `scope_calibration_info` report the stages, capture tools warn after a flagged full-rate capture (f519c17).
- Added: protocol 1.22 (fw 0.2.72): GET_LINK_STATS counters 64-67, `EventLog.fpga_trace` and
  `Scope.event_log(fpga_trace=...)`, `scope_event_log(fpga_trace=...)`, `ext_shift_legacy`; the simulator models the
  ADC pipeline behind a legacy EXT trigger, the trace switch and an exact READ_TRACE (d6de414); 0x1538+ without
  INTERLEAVE_UNVERIFIED (267c1be).
- Added: protocol v1 frame codec, serial/TCP transport and device simulator (0d8b40f, cc1c908, d888fb3).
- Added: high-level client, analysis, FastMCP server and tests (8c80c1e). Also an in-process
  simulator (`--sim`) and the README (a60d35a).
- Fixed: Windows stdio deadlock on the first scipy import (6f43acd).
- Fixed: Windows serial stalls and corruption on large responses (c265992). The port is now never
  reconfigured after open, and reads are driven by `in_waiting`.
- Added: protocol 1.1 support and link robustness work (55f373e).
- Added: protocol 1.2 support (20b4d8b).
- Added: `fnirsi1013d-flash` FEL dev loop with per-command timeout classes (136eb1b), and `--sha256`
  (20b4d8b). ENTER_FEL is retried (8c28543, 0ade410).
- Added: `fnirsi1013d-bench` (8c28543).
- Added: collaborative mode, protocol 1.3, on the host side, in the simulator and in the vectors (f88c9e3).
  Follow-ups: 319904a, 4568913, 51ddb13.
- Removed: the provisional 8 KiB Windows response cap (19ac919).
- Added: per-unit, per-core voltage calibration with `scope_calibrate_volts` and `scope_calibration_info`
  (bf4a4bb, a66353e, a9232a5).
- Added: SD sector commands with `fnirsi1013d-flash --persist` and `--restore` (9e79583). The SD API in
  `Scope` came next, with the `fnirsi1013d-sd` CLI, `scope_sd_info` and a version check before a persist
  (c4b9735). A persist resumes after a USB drop (83b20c9).
- Changed: GET_LINK_STATS names for the fw 0.2.4 and 0.2.5 counters (83b20c9, cf77969).
- Added: agent measurement guide, the fnirsi-scope skill, and Codex and user-scope MCP setup (dc7f4b1).
- Added: protocol 1.7 support (7f364a8). `scope_spectrum` reads the scope's spectrum view, and
  `cross_check` recomputes it on the host from the same capture. `scope_status` shows the display mode.
  `scope_event_log` and the soak tool decode the bus-event ring and event types 16-19.
- Added: `fnirsi1013d-bench --fft` runs FFT_BENCH from the package (d1fe2e9).
- Added: protocol 1.9 decimation filter (0de32dd). `scope_set_decimation` sets it. Captures read the
  16-bit samples, and the simulator has a 0x1534 variant. The measurement guide explains choosing a filter
  for decay curves.
- Added: protocol 1.10 calibration v2 (f2d8008). The volts model uses the scope's per-core zeros for each
  clock class, and `scope_calibration_info` shows them.
- Added: protocol 1.11 compensation FIR (caab0eb). The `+fir` filter choices drive it, and event types 1-4
  carry the USB suspend fields. `fnirsi1013d-soak --mode reopen` runs the suspend / resume bench.
- Changed: protocol 1.12 calibration v3 (62da1e0). The volts model applies the scope's per-core, per-class
  zeros and gains on every read path, and `scope_calibration_info` shows the gains. Calibration v2 is refused.
- Added: protocol 1.13 display modes (8b6a736). `scope_status` names the waterfall, density and phosphor views,
  and the capture tools add a caveat while the phosphor view is on.
- Added: host-driven Bode sweep, `scope_bode_sweep` (tier 3) and `fnirsi1013d-bode` (docs/plans/bode-design.md
  steps H1-H3). Clean-edge tones 50 MHz / M, coherent 16-bit CIC3 + FIR records, single-bin DFT; magnitude, phase,
  markers and Q, quality flags, background floor, CH2 auto-ranging with the splice, thru calibration, CSV / JSON /
  NPZ. Planner, DFT and markers in f0940ee (plan vectors docs/bode-plan-vectors.json), runner and CLI in 363f676,
  the tool in d3a16bb. The simulator has an RC / series RLC DUT on the generator (1d46cf8). Not benched yet.
- Added: protocol 1.15 calibration v4 (fw 0.2.50, 5f6bc0d). GET_CAL parses 288 bytes; the volts model takes the
  tracked full-rate A - B (d, e) and common mode (cm) out of READ_RAW and 16-bit samples as the scope does in its own
  readouts, re-reading GET_CAL at most a second old; `scope_calibration_info` shows the tracker and the class probe in
  words (tracking / frozen / idle, age, d, e, q, cm). The simulator models the drift (`SimConfig.v4`).
- Added: protocol 1.16 diagnostics readers (fw 0.2.52, b830434; protocol row 55, 8614032). `scope_health` (GET_HEALTH: USB state,
  CP15, unit life, settings state, the stored restart record, in words), `scope_sd_info` reports the card image's
  identity and whether it is the running build, `scope_calibration_info` the calibration provenance, and
  `scope_save_report` has the scope write its report file to the card. Codecs for the stored layouts are checked
  against the `diag_layouts` vectors; the simulator answers all four.
- Changed: the package works installed from the wheel, outside a checkout (8ea8886). The server's data dir and
  audit log default to the per-user `~/.fnirsi1013d` (`FNIRSI_MCP_HOME` or `--home`; the specific variables and
  arguments still win) instead of a directory next to the package. The flash image, SD backup dir, `bench_link.py`
  and vectors file default to the checkout's only when running from one; otherwise `--image`, `--backup-dir`,
  `--bench-link` and `--file` are required and their absence is reported before the scope is touched.
  `fnirsi1013d-sd write` gains `--backup-dir`. `fnirsi1013d-mcp --list-tools` prints the tools, the data dir and the
  audit log without a scope.
- Added: CI job `wheel` (0e1d36b): the wheel, built as for a release, installed into a fresh venv on Linux and
  Windows, then `--list-tools` and an MCP stdio session on the simulator (`.github/scripts/wheel_smoke.py`).
- Changed: install and Claude Code / Codex setup for a wheel user, `.mcp.json.example` in place of the tracked
  `.mcp.json` (ef8aa30).
- Fixed: Bode sweep with CH2 saturated by the DUT's DC level (bench 2026-10-19: wiring B puts the DUT 1.24 V below the
  probe reference; on 0.1 V/div the record was flat and centred, and the sweep reported empty points). The point is
  now flagged `ch2_overload`, auto ranging steps CH2 back up, a fixed range stops with the remedy, `ch2_coupling='ac'`
  (`--ch2-coupling ac`) is new, and an offset that runs out of PWM range is a caveat instead of an exception. Wiring A
  (DUT ground on the probe clips) is the documented default after the bench showed both wirings within 0.4 dB
  (416f536).
- Added: protocol 1.17 host side (fw 0.2.58, FPGA 0x1536; 4699593, docs 6bd09aa). `scope_capture_segments` takes many
  triggers in one FPGA run with 5 ns timestamps (circular runs, STOP keeps what the run has), `scope_averaged_capture`
  gains `hardware=true` (records summed in the FPGA, read as exact sums), `scope_status` shows the bitstream's features
  and the UI's Average. The client decodes GET_STATUS 48, GET_DECIM 36 and GET_CAPTURE_INFO 96 bytes and the sequencer
  commands; the simulator has a 0x1536 variant (`al3s`). Not yet run on the unit.
- Added: protocol 1.19 host side (fw 0.2.62, FPGA 0x1538; 81a1a31). `scope_health` gains `encode_check` (GET_HEALTH
  104 bytes: how 200 MSa/s captures are checked for a garbled ADC core, the last 0x33 byte and its failing pins,
  captures checked / garbled / re-taken), capture tools add a caveat while the last full-rate capture was accepted
  garbled, `scope_event_log` decodes event types 21 and 22 in words, `scope_status` lists the `enc_check` feature.
  Simulator variant `al3e` (0x1538).
- Added: protocol 1.20 host side, the on-device Bode sweep (fw 0.2.66; 0a8e94d). `scope_bode_sweep(where='device')`
  lets the scope run the sweep and show its Bode plot, polls READ_BODE and returns the same table, markers and files
  as the host sweep (flags mapped to the same names, f recomputed from the DDS period), with the device's thru
  (`thru_cal='device'`) and `close_view`. Capture tools caveat the Bode view; `scope_status` shows display mode
  `bode` and the `bode` feature. The simulator runs device sweeps with the host's engine, so device and host agree
  there within 0.02 dB / 0.2 deg.
- Added: `scope_report` and `fnirsi1013d.report` (1a3c0aa). A saved result (capture, averaged capture, decay fit,
  segments, FFT, the scope's spectrum, a host or device Bode sweep) becomes a PNG plot and a self-contained HTML page
  (plot, table, caveats, the generating command; no scripts or CDNs) under `~/.fnirsi1013d/reports/`. Matplotlib is
  the optional extra `plot`; without it the page carries the numbers. The guide and the skill tell agents how to
  show them (section 7a "Presenting results").
- Added: protocol 1.21 host side, CAL_PROBE (fw 0.2.67, provisional numbering; 516b76a, b3b9c51). `scope_cal_probe`
  (tier 2, diagnostic) runs the calibration wizard's zero measurement of one channel and range (or the whole zero
  step) on the scope and returns the verdict, the failing point and per point and core the mean, RMS, extremes and
  clipped samples; the simulator models the wizard's points with the CLIP and NOISE checks.

#### Tooling, FPGA and documentation

- Added: FPGA bitstream **0x153F** in `fpga/al3/dist` (unbenched, not flashed; the firmware still runs on 0x153E):
  both ADC cores of a chip are captured at one instant, so with Filter Off a ring word holds the designed pair, core B
  half a word before core A, at every rate. The 2026-11-06 bench found core B one conversion late at most dividers and
  stages on 0x153A..0x153E (zigzag edges, a 1 kHz square read as 2006 Hz at 20 kSa/s): the unit's ADCs release both
  output buses after the B encode, not each after its own. One capture stage per chip in 0x63 (bits 2:0 / 8:6, used at
  200 MSa/s and with the filters; none at the divided rates), power-on 0x06DB; core A one word earlier at dividers 1 to
  3. `fpga/al3/tb/tb_adccap.v` models that release (edge, delay and pairing as parameters), reproduces the bench's rows
  on the unchanged 0x153E source and checks the order strictly on the design; `tb/run.sh` step 11 runs both. The
  firmware contract and the bench list: `fpga/al3/AGENTS.md` "0x153F, the paired capture"; `fpga/al3/README.md`
  section 22 (ea38475). The review of the branch (2026-11-07) traced the two residual `tb/run.sh` failures (tb_seg seed
  12345, tb_fir seed 4242) to the testbenches and fixed them there, the bitstream unchanged: a stimulus process that
  waits on a dut write clock signal now returns to the integer-nanosecond grid (`regrid` in the four equivalence
  testbenches; README section 20 addendum), and tb_fir no longer hands the 0x1534 reference its core-swap bit before the
  last equivalence phase. `tb/run.sh` is ALL PASS on seeds 12345 and 4242.
- Changed: `firmware/tools/bode_cells.py` prints each record's CH1 fundamental in codes and `NO TONE` when there is
  none, and counts the toneless records at the end (fpga-gen13: the 2026-10-20 19:52 bench on 0x153B read the leak of
  toneless records as splices; fpga/al3/AGENTS.md "0x153B 'spliced' on the unit"). `fpga/al3/tb/tb_timeout.v` gets case B,
  that bench's host capture byte for byte (D 199 CIC3+FIR, pretrigger 3000, total 6000, untriggered with the force and
  triggered) with READ_RAW's split read at the ring end; `TIMEOUT_BENCH=0` skips it.
- Changed: `make_sd_image.py` and `make_release_sd_package.py` accept a scope image up to sector 16383 (was 2047);
  `make_sd_image.py write` refuses a card whose partition starts before the image's end with the start it needs and the
  steps, notes a partition below 16384 that still fits, and `--create` makes an 8 MiB image (1563daf).

- Added: `firmware/tools/make_sd_image.py` and `mksunxi.py` (2633b3f). They write only the parts you pass
  and never zero sectors 708-710.
- Added: SPI flash tools for the FT2232D, `spiflash_d2xx.py` and `spiflash_ftdi.py` (71774ff, 108df11, fee75d9).
- Added: T8 calibration bench helpers (b712f6c, 133767f, 27e368e).
- Added: AL3 FPGA project sources and a headless Anlogic TD flow. The flow rebuilds Atlan4's 0x1532
  bitstream byte-identical (e790a7d, 42c79dc).
- Fixed: FPGA 0x153A (f735fae): at 200 MSa/s one or two ADC cores per chip returned rail values and old/new bit mixes
  whenever their samples lay in codes 128..145 (0x1537..0x1539; the lanes changed with every build). The FPGA sampled the
  ADC pins at a placement-dependent instant inside the AD9288's 4 ns data transition. Every pin is now captured in an IOB
  register at a selectable 2.5 ns stage per core, referenced to the write clock edge the core is encoded on, so the
  capture is placement- and rate-independent and the word is B first by T/2 at every rate; outlier counters (read 0x36)
  and the stage register 0x63 let the firmware self-check and train the capture at a quiet input. Legacy data are 4 words
  (200 MSa/s) / 3 words later than on 0x1539 and EXT is not delayed: the firmware's EXT offsets must follow
  (fpga/al3/README.md section 10, docs/protocol.md 5.1). Not flashed yet.
- Fixed: FPGA 0x1539 (b4bd8b0): sample bytes read back near code 128, and across any code boundary where several
  bits change, could come back as a mix of two successive bytes on some ADC cores (0x1532..0x1538: the FPGA changed
  the byte on the clock edge right before the MCU read it, about 10 ns too late). The byte now changes at the start
  of each bus strobe. No firmware change; calibrations taken on 0x1537 / 0x1538 should be redone.
- Added: protocol specification, MCP tool surface, hardware preparation guide and roadmap (9d32933,
  1bd4179, a947e78).
- Added: CI and release workflows, `tools/make_release_sd_package.py` and `docs/releasing.md`.
