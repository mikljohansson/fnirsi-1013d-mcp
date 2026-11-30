# The screens

The **Menu** button (top left) opens the main menu. It always shows the same eight rows, top to bottom: Scope,
Spectrum analyser, Frequency response, Saved pictures, Saved waveforms, Settings, Diagnostics, USB drive. The first
three are modes: each one changes what the scope measures. The rows below them are utilities. There is no marker for
the current mode; the screen shows it. This page follows the menu from top to bottom. The rules all screens share are
in the [UI guidelines](../ui-guidelines.md).

## What every mode shares

**Top bar.** The same in every mode: Menu, the CH1 and CH2 chips, the brightness sun, the ACQ chip, Move fast / Move
slow, the trigger chip with the run state, the generator button and the battery. A green **MCP** chip shows while a
program on the PC has the scope's serial port open or has sent it a request in the last moments.

- Tap a channel chip for the input: V/div, coupling, probe factor, invert.
- Tap ACQ for the acquisition: Sample Rate, Time per Division, Memory, Roll mode (green while on; the ACQ chip then reads Roll), Average
  mode (every displayed trace is the mean of N records, N chosen so the records fit 40 ms: up to 64 at 200 MSa/s, 4 at 1 MSa/s with the filter, single records at 10 kSa/s and slower; the same kind of result whatever the filter and time base), Filter and Sample. The menu also shows the pass time, how long one screen update takes.
  The Sample Rate and Time per Division choices stand in grids of five columns; a grey time/div cannot show the record
  at this rate. While stopped, a tapped sample rate is the setting for the next RUN: it shows green and in the ACQ chip,
  the record on screen keeps the rate it was taken at (its trace, cursors and measurements), and RUN starts at the new
  rate. The white time/divs are then those both the record and the new rate can show. In roll mode the rates are grey.
  A computer that sets its own sample rate over USB (any rate 200 MHz / n) leaves your time base as it was: while its rate
  runs, the ACQ chip shows that rate and what one division of the drawn trace lasts (for example 20MSa/s and 5us/div
  where your setting says 500KSa/s and 200us/div; or an uneven value such as 2.5us/div), and the time cursors, the
  Freq, Period and Width cards and the spectrum read the record's real times. A sample rate set on the scope (a rate
  box, or a time/div that brings its own rate) ends the computer's rate.
- **Filter** (the third box of the row): below 200 MSa/s the FPGA filters the 200 MSa/s samples down to the rate
  instead of skipping them, and the record holds 16-bit samples. A tap steps **Off** -> **Hi-Res** -> **Anti-alias**
  -> Off; green means a filter is on. **Hi-Res** (as Tektronix and Rigol call it; Keysight's High Resolution) is the
  mean of the samples in each interval: less noise, more resolution, no overshoot on edges, and it rejects signals far
  above the rate. **Anti-alias** keeps the passband flat to a quarter of the rate and rejects everything above half of
  it the most (the Spectrum's default), at the cost of up to about 7 % overshoot on a square wave's edges. The Scope
  defaults to Hi-Res, the Spectrum analyser to Anti-alias; each keeps its own choice (settings saved by an older
  firmware with its defaults, CIC2 and CIC2+FIR, load as these). A program on the PC can set other
  filter modes (CIC2, CIC3, boxcar+FIR, CIC2+FIR): the box then shows that name, and a tap goes to Off. With a filter
  on, memory depths above 6000 are not offered.
- **Sample** (the fourth box of the row under the sample rates, Scope only): **Normal** stores the samples as before;
  **Peak** (peak detect) stores, for every sample the record keeps, the lowest and the highest of all the samples the
  ADC took at 200 MSa/s in that interval, so a spike shorter than the sample interval still shows. A tap toggles; green
  means Peak. With Peak the **Filter** and **Average** boxes turn grey and keep their values, and the Memory column says
  why: "Peak:" / "Filter and" / "Average" / "not applied". Back to Normal, both are as they were. A Peak record holds
  at most 6000 samples, so the depths above 6000 are not offered (as with a filter). At 200 MSa/s every sample is stored
  anyway, so Peak draws that record as bars. In roll mode the Sample box is grey with its value kept, and the column says
  "Not in" / "roll mode". The Spectrum analyser's ACQ menu has no Sample box: it always takes normal records. Sample is
  kept with the saved settings; Restore default settings sets Normal.
- Tap the trigger chip for the trigger: Auto, Single or Normal, the edge, the source (CH1, CH2 or EXT), the position,
  Always 50 % and the trigger type. The chip's second line shows the source and a symbol of the type and its edge: a
  rising or falling edge for Edge, one full pulse (positive or negative) for Pulse, two short edges and one tall for Nth.
- **Trigger type** (the menu's last row): **Edge** triggers on the edge, as always. **Pulse** triggers on the trailing
  edge of a pulse shorter than, or longer than, a width: the edge row becomes **Pulse polarity** (Positive / Negative),
  and two rows appear under the type: **Width**, stepped with - / + through 10ns .. 10s (only the steps the sample rate can
  count are offered), and **Pulse** Shorter / Longer (a tap toggles). **Nth** triggers on the Nth counted edge: the rows
  are **N** (1 .. 65535; - / + by 1, or tap the number for the keypad) and **Idle**, the time the signal must hold without
  an edge before the count restarts (Off counts from the start of the acquisition). The Width and Idle times are kept
  when the sample rate changes; one the new rate cannot count snaps to the nearest step it can, and the plot says
  "Width set to 5us for this rate" (or "Idle set to ...") after any time/div notice. In the waveform viewer the rows
  show the stored trigger and are inert. A trigger set from the PC shows here too (a width that is not a step shows as
  the nearest one).
- The run-state chip beside the trigger reads STOP, RUN or WAIT (a single shot waiting for its trigger).
- The sun switches the screen to full brightness and back.

**Right bar, first page.** The same slots in every mode: CTRL, RUN/STOP, SAVE WAVE, T CURSOR, V CURSOR, MEASURES,
SAVE PIC, AUTO SET. AUTO SET is at the bottom so that pressing RUN/STOP over and over in single trigger never hits it
by mistake. The RUN/STOP button shows what a tap does: green RUN while stopped, red STOP while running. A
mode that has no use for a slot leaves it empty.

**Right bar, CTRL page.** CTRL switches the bar to the page of controls for how the plot is shown. The order is the
same in every mode: Display first, then the mode's own analysis controls, then Grid. A button that holds a value shows
it and opens a fold-out beside the bar. A tap outside a fold-out closes it and does nothing else.

**Bottom row.** Measurement cards, chosen with MEASURES. Each card is a name in the colour of its source and a value.
The Scope's row has six places, shared by the two channels: a channel alone has all six, and a channel with more than
three cards takes the places the other does not use. With more cards chosen than fit, the last place reads
"+N more"; a tap on it (in the Scope, on any card of that channel; in the Spectrum and Frequency response, on any card)
shows every card in rows above, and a tap on "Show less" or any of those cards folds them again. Expanded or folded is
one setting for all three views. The scope remembers whether the cards are expanded, also after power-off. A tap on a card never changes V/div or the time base. Under the cards is the slider row: a small overview
of everything the plot shows a part of, with a window for the part on screen. Drag the window to move it, or tap the
track outside the window to jump there.

**Warnings.** One orange line at the top middle of the plot. It states the consequence, then what to do, for example
"CH1 overrange: increase V/div".

## Scope

The oscilloscope: two channels at up to 200 MSa/s each.

![Scope view](screenshot:scope)

**Measurement cards.** MEASURES opens "Scope measurements". It offers twelve measurements per channel: Vmax, Vmin,
Vavg, Vrms, Vpp, Vp, Freq, Period, +Width, -Width, +Duty, -Duty. Choose the source (CH1 or a reference trace) at the
top of the menu. A new unit shows Freq, Vpp and Vavg on each enabled channel. The cards appear in the order you chose
them; the number at the top left of each item in the menu is its place. Freq, Period, the widths and the duties show
a grey "---" while the record holds fewer than three crossings (a flat trace, or a time base too fast to hold a
period: zoom out). The values are taken over the whole record, and Vrms
includes the DC level. On the trigger channel Freq, Period, the widths and the duties come from the FPGA's hardware
counter instead, counted over 100 ms with thresholds that follow the signal (centred between its lowest and highest
level): at 200 MSa/s, or with a filter or Peak, on every sample; with Filter Off below 200 MSa/s on the samples of the
chosen rate, and then only from 20 kSa/s up and while the signal's high and low times are at least two samples each (up
to a quarter of the sample rate for a 50 % signal). Otherwise, for a moment after the signal or the range changes, and
for a signal smaller than about half a division, they show the record's values. A signal above half the sample rate
with Filter Off reads as its alias, on the trace and on the cards: nothing on the screen shows it; Anti-alias does.

**Touch on the plot.**

- Drag a pointer at the left edge to move that channel or reference trace up or down.
- Drag a trace, a cursor or the trigger level pointer to move it.
- Drag an empty part of the plot sideways to move the trigger point.
- Tap the empty plot to zoom. The middle of the left half shows a slower time/div, the middle of the right half a
  faster one. The top band makes the channel more sensitive (CH1 on the left half, CH2 on the right), the bottom band
  less sensitive.

**Time/div and sample rate.** While the scope is running, the time/div picks the sample rate. Each zoom step takes
the fastest rate whose record covers the ten divisions with at least ten samples per division. Zooming in ends at
10 ns/div at 200 MSa/s. Zooming out ends at 200 ms/div, at the border of roll mode. A rate you pick by hand in the
ACQ menu holds until the next zoom step. When a rate makes the time/div impossible, the time/div snaps to the nearest one
that works, and "Time/div set to ... for this rate" shows for a few seconds. While stopped, the record on screen keeps
its rate: the zoom goes only as far as that record allows, then says "Stopped: press RUN to zoom further".

**20 and 10 ns/div.** At 200 MSa/s a division of these two holds only four or two samples. The scope draws the curve
between the samples with sin(x)/x interpolation, as bench scopes do, and marks each real sample with a dot, so you
can tell what was measured from what was computed. The time/div is orange in the ACQ menu and in the top bar while
the trace is interpolated. AUTO SET stops at 50 ns/div; the two faster ones are yours to choose.

![A 10 MHz square wave at 10 ns/div: the interpolated curve with a dot on every sample](screenshot:interpolated)

![The ACQ menu at 20 ns/div: the interpolated time bases in orange](screenshot:acq-menu)

**Roll mode** (ACQ > Roll, the time bases 100 ms/div to 50 s/div). The trace scrolls: the newest point enters at the
right edge and older points move left, one screen column per point, both channels at once and without pause. Each
point is the average of the samples of its column, so a signal faster than the column shows as its mean. The samples
come from the FPGA's streaming logger, 200 samples per second per channel at 2 s/div and slower, rising to 4000 at
100 ms/div. The trigger works as before in roll mode. Auto rolls at once. Normal and Single wait until the trigger
channel crosses the level pointer in the chosen direction, then roll 3000 points. After that, Single stops and Normal
waits again. EXT does not exist in roll mode: the line "No EXT trigger in roll mode: runs as Auto" says so. A capture
or a log started from the PC stops the roll, as it stops the normal acquisition. Press RUN to roll again.

**CTRL page.**

| Button | What it does |
|---|---|
| Display | Normal or X-Y, and the Phosphor switch (below) |
| Trace style | Linear, Dots or Bars (called Peak in earlier versions: one vertical line per column from the lowest to the highest sample). Grey in X-Y and while Sample is Peak |
| Grid | Grid lines on (green) or off (grey) |
| V+ / CH1 / V- | One V/div step for CH1 |
| V+ / CH2 / V- | One V/div step for CH2 |
| 50% TRIG | Sets the trigger level to the middle of the signal |

**Phosphor.** The Phosphor switch in the Display fold-out draws the traces as a graded picture: bright where many
records hit, dim where few did. Jitter and rare glitches show with their relative frequency. Its second line shows
the records per second ("55 wfm/s"). While it is on, the fold-out adds:

- Persistence: 0.2 s, 1 s (default), 5 s or Infinite. The time a pixel that is no longer hit takes to fade.
- Palette: Mono (the channel colour) or Heat.
- Clear: clears the picture.

The picture clears by itself when what a pixel means changes, for example on a V/div or time base change. It is not
available in roll mode ("Not in roll mode"). The scope draws about 30 records per second, so a rare event needs time to
show.

**A peak-detect record** (ACQ > Sample Peak) is drawn as one vertical bar per screen column, from the lowest to the
highest value the column covers, in the channel colour (red when either value reached the end of the ADC's range).
Phosphor adds the bars the same way, each column once per record. X-Y and the measurement cards use the middle of each
pair (the value the PC also gets as the trace).

![Phosphor view](screenshot:phosphor)

Phosphor also works with Display X-Y: the figure of CH1 against CH2 accumulates instead of the traces. The picture below
is a two-stage RC ladder on the calibration post (1 kOhm, 15 nF, 1 kOhm, 15 nF; CH1 on the first node, CH2 on the second)
while a host script sweeps the generator from 1 kHz to 15 kHz: each frequency draws its own loop, and the persistence stacks
them.

![Phosphor view in X-Y](screenshot:phosphor-xy)

**Warnings.** "No channel enabled: switch on CH1 or CH2", "X-Y needs both channels: switch on CH1 and CH2", "CH1
overrange: increase V/div" (or CH2), "No trigger: check the trigger level" (with trigger type Pulse "No trigger: check
the level and Width", with Nth "No trigger: check the level and N" or "No trigger: check the level, N and Idle").

## Spectrum analyser

An FFT of the channels on the scope. The Scope row of the main menu brings the oscilloscope back. Roll mode is switched
off when you enter, and the warning line says "Roll off for the spectrum".

![Spectrum analyser](screenshot:spectrum)

**Levels.** The vertical axis is in dBV, the RMS level of a sine. In current mode (a probe set to A) it is dBA. The
plot has eight divisions. A white triangle marks the highest peak.

**Span and centre.** The view shows a span around a centre frequency. The span steps through 1, 2, 5 Hz up to 20 MHz,
then the whole axis 0 to 25 MHz. The front end rolls off near 30 MHz, so the view stops at 25 MHz.

- Tap the right half of the plot to narrow the span one step, the left half to widen it. The centre stays.
- Drag the plot or the slider window to move the centre. The slider track shows the whole axis the current sample
  rate covers.
- Each zoom step also sets the sample rate: the slowest rate that covers the span and takes at most about 2 s per
  record. A move never changes the rate. To look above the end of the track, zoom out, move, and zoom in again.
- After a rate change the view says "Waiting for a capture at the new rate" until a new record arrives.
- While stopped, the record keeps its rate. Where only a new record could go further, the view says "Stopped: press
  RUN to zoom further".

**AUTO SET** finds the signal and sets the FFT length, window, scale, reference level and span from it. It takes one
to two seconds, and the button reads "Auto..." meanwhile. A second tap, or any touch on the plot, cancels it. It needs
RUN and the trigger mode Auto or Normal; otherwise the view says "Auto needs RUN: press RUN" or "Auto needs trigger
mode Auto or Normal".

**CTRL page.**

| Button | Fold-out rows |
|---|---|
| Display | Spectrum, Waterfall or Density. In Waterfall and Density also Channel (CH1 or CH2) |
| Analyse | Analyse (CH1, CH2 or CH1 + CH2), FFT length (1024 to 4096; "(record)" when the record holds fewer samples), Window (Hann, Flat top, Rect), Average (Off, 4, 16, 64, Max hold), Scale (5, 10 or 20 dB/div), Ref level (- / +, the level of the top line), Reset |
| Grid | The plot's grid on or off. The level labels stay |
| V+ / CH1 / V-, V+ / CH2 / V- | One V/div step for the channel |

Reset puts back 2048 points, Hann, 10 dB/div, 0 dBV at the top and the whole axis of the current rate. Average 4 is
the default. It averages the dB levels over the last captures, which steadies the display; on noise it reads about
2.5 dB low.

**Waterfall and Density.** Both show one channel, chosen in the Display fold-out. Waterfall adds one row per capture
at the top, coloured from the bottom line (black) to the reference level (white). Density counts how often each point
of the plot is hit, with a slow fade, from "rare or old" to "frequent". Both clear when the axis changes. While stopped
they wait for RUN.

![Spectrum waterfall](screenshot:spectrum-waterfall)

**Measurement cards.** MEASURES opens "Spectrum measurements": per channel Peak, Level, THD and Noise, and for the view
RBW, Span, Center, Time and Capture. Time is the history the waterfall shows. Capture is the time one record takes
(memory depth / sample rate). THD reads "f0 too low" or "f0 too high" when the fundamental is too close to an end of
the axis. The 8-bit ADC limits THD to about 0.3 %.

**Warnings.** "CH1 overrange: increase V/div", "Aliasing possible: set Acquisition > Filter Anti-alias" (below 200
MSa/s with the filter off), "Stopped: press RUN to fill the view",
"No trigger: check the trigger level" (or the trigger type's hint, as in the Scope).

## Frequency response

Measures the frequency response of a passive two-port, such as a filter, a divider or an LC tank, with the scope
alone. The calibration post drives the device under test (DUT), CH1 reads its input, CH2 its output. The view plots
CH2 / CH1 as magnitude in dB (cyan, left axis) and phase in degrees (pink, right axis) against frequency.

!!! warning "Passive or buffered devices only"
    The post is a 3.1 Vpp square wave through 1 kOhm, and that resistor is its only protection. Never connect a coil
    that is driven by something else, a MOSFET drain, or anything else that can push current into the post.

**Wiring.**

1. Connect the calibration post to the DUT's input.
2. Put the CH1 probe tip on the DUT's input and the CH2 probe tip on its output.
3. Clip both probe grounds to the DUT's ground. Do not ground the DUT on the USB connector's shell: that ground sits
   about 1.2 V below the probe ground.
4. The bench sweeps use both probes at 1X.
5. A DUT with a DC path from its input to its ground, such as a resistor divider or a coil, draws its current
   through the ground clips. Below about 1 kHz that adds the same error to both channels: a 1 kOhm over 100 Ohm
   divider would read about -15 dB instead of -20.6 dB at 100 Hz (calculated). Read such a DUT above about 1 kHz
   ([Generator](generator.md#a-load-on-the-post-shifts-the-readings)).

**Entering and leaving.** The view takes over the generator, both channels, the time base and RUN/STOP. Leaving
through the Scope or Spectrum analyser row gives every one of them back as it was. Nothing is driven until a sweep
starts. Until the first point the top line says: "Connect the calibration post and CH1 to the input, CH2 to the
output, grounds on the probe clips. Press RUN." An EXT trigger is set to CH1 on entry, because the EXT input is the
generator's pin.

![Frequency response, before the first sweep](screenshot:frequency-response)

**Right bar, first page.**

| Button | What it does |
|---|---|
| RUN/STOP | RUN repeats sweeps; each new sweep overwrites the chart point by point. STOP ends the sweep after the capture in progress. The measured points stay |
| AUTO SET | Finds the span, Settle and CH2 range, runs one sweep and stops (below) |
| T CURSOR | Cursors C1 and C2. They snap to measured points. Drag a flag, or tap the plot to move the nearer cursor. The box at the bottom left shows f, level and phase for C1, C2 and C2-C1 |
| MEASURES | "Frequency response measurements": Level, -3dB, BW, Peak, Q, Ph45, Ph90, Ph180, Sweep, Thru. Defaults: -3dB, Peak, Q, Level |
| SAVE PIC | A screenshot |
| SAVE WAVE | The sweep table as a CSV file, `bode/FR00001.CSV` and up. Read it on a PC through USB drive |

V CURSOR is empty in this mode. Before the first sweep the cards read "no sweep"; while a new table fills they read
"sweeping"; a marker that is not in the data reads "not found". White triangles on the chart mark the -3 dB points,
a resonance peak and the phase crossings.

**AUTO SET** runs an overview from 100 Hz to 10 MHz (20 points). For a sharp resonance it measures up to three finer
passes around the peak. Then it sets Start, Stop, Settle and the CH2 range, runs one sweep and stops. The chart and the
cards show that sweep. It never starts RUN; press RUN yourself to repeat. The button reads "Auto..." until the last
sweep ends. A second tap or STOP ends that sweep early and keeps the points measured so far. A tap during the overview
cancels AUTO SET and says "Auto set cancelled: settings kept".

AUTO SET chooses CH2 range Constant when the response inside its span stays within 20 dB, and sets CH2's V/div (the
CH2 button shows it), so RUN then switches no relay. Otherwise it chooses Auto, and the relays click where CH2 needs a
different range. A flat response gives "No corner from 100 Hz to 10 MHz" and one sweep at the span you had.

When the result does not add up, AUTO SET stops, keeps your settings and says why on the top line:

| Message | Likely cause |
|---|---|
| Auto set: no consistent response. Check wiring | A loose probe or ground clip. Also a DUT that oscillates, a notch deeper than 20 dB that falls on one point, or a response that changes between passes |
| Auto set: peak not confirmed: sweep by hand | A resonance too sharp for the overview's points. Set Start and Stop around it in CTRL > Sweep and use Single sweep |
| Auto set: CH1 level low: CH1 tip on the DUT input? | CH1 sees too little |
| Auto set: no response: CH2 tip on the DUT output? | CH2 sees nothing |

**CTRL page.**

| Button | Fold-out rows |
|---|---|
| Display ("Overlay", "Mag", "Phase") | Overlaid, Magnitude only, Phase only; Frequency axis Log (default) or Linear. Linear changes only the drawing: the points stay log spaced |
| Sweep ("50 pt") | Start (1 Hz to 5 MHz, default 100 Hz), Stop (10 Hz to 10 MHz, default 1 MHz), Points (10, 20, 50, 100), Settle (Fast, Normal, Resonant, High Q), CH2 range (Auto, or Constant and the CH2 V/div), Single sweep |
| Thru ("None", "On", "Off", "Stale", "Meas.") | Measure thru, Apply, Clear |
| Trace style | Lines (default) or Dots |
| Grid | The grid on or off |

- Start and Stop step in 1-2-5 steps; tap the left half of the row to go down, the right half to go up.
- Settle is how many periods each point waits before it is recorded: Fast 3, Normal 10, Resonant 50, High Q 200. Use
  a longer Settle for a sharp resonance.
- CH2 range: a tap switches between Auto and Constant. Constant sweeps every point on the V/div of the CH2 menu (the
  CH2 button in the top bar) and never changes it; the CH2 button shows the V/div. Choosing a V/div in the
  CH2 menu while this view shows sets Constant; a sweep in progress starts again on the new V/div.
- Single sweep keeps the panel open and shows what a tap does. Stopped, green "Single sweep" with the estimated time
  ("about 3 s") runs one sweep. While RUN repeats, green "STOP after this sweep" makes the current sweep the last.
  During a single sweep, red "Stop sweep" with the progress ("12 / 50") stops it. It is grey during AUTO SET.
- Thru removes the difference between the two channels. Put both probe tips on the DUT input and tap Measure thru;
  that runs one sweep. Apply divides it out of later sweeps. Its second line says whether it "matches this sweep".
  The thru is kept until power-off, and it turns stale when Start, Stop or Points change.

![Frequency response after a sweep](screenshot:frequency-response-sweep)

**Points shown grey** did not pass a check, for example "unsettled", "near floor", "CH2 small" or "CH2 clipped". The
cursor box names the reason. They are never joined to the curve, and the measurement cards (Level, -3dB, Peak, Q and
the others) leave them out. "CH2 small" means CH2 saw less than 3 ADC codes: too little to measure. At the finest range
(100 mV/div) what CH2 shows there is often pickup from the generator, not the circuit.

**Slider row.** The track spans 1 Hz to 10 MHz on a log scale, and the window is Start to Stop. After AUTO SET the track
shows its overview. Drag the window to move Start and Stop together. On release a running sweep restarts at the new
span; while stopped, one sweep runs there.

**Top bar in this mode.** The ACQ chip reads "Set by the sweep": the sweep picks the sample rate for each point. While
a sweep runs, the generator button shows the tone being measured, and a tap on it says "Driven by the frequency response
sweep". When no sweep runs, the post carries your own generator setting again. The trigger menu says "Not used by the
sweep" as its last row and shows no Width, N or Idle rows: the sweep's captures use the edge trigger whatever type is
chosen; the type stays for the Scope.

**Warnings while sweeping.** Among others: "CH2 overrange: increase V/div in CH2 menu or Auto", "CH2 small: decrease
V/div in CH2 menu or Auto", "N points not settled: choose a longer Settle", "CH1 level low: the DUT loads the 1 kOhm
source", "CH1 level low above 2 MHz: the x1 probe rolls off", "Thru does not match this sweep: measure again", "DC
level beyond the offset range: AC-couple DUT", "Sweep stopped: the PC took over", "ADC readout fault: see
Diagnostics".

When CH2 is already at its finest range and still too small, two lines say where and what helps:

```
CH2 too small above 541 kHz to measure: set Stop below it or press AUTO SET.
Less pickup: short ground lead on CH2.
```

The frequency is where the points that cannot be measured begin. Above it the response is below what the scope can
see. Set Stop below that frequency, or let AUTO SET choose the span. A short ground lead on the CH2 probe, close to
the DUT output, picks up less of the generator.

The same measurement from a PC: `scope_bode_sweep` and `fnirsi1013d-bode` ([mcp README](../../mcp/README.md), "Bode
sweep").

## Saved pictures

The file browser for the screenshots that SAVE PIC writes to the card (BMP files in `pictures`). Tap a thumbnail to
open the picture. A delete asks "Delete from the SD card?" with Cancel and Delete. Files carry the time when a clock
module is fitted and switched on, else the file name (Settings > Files > Stamp screenshots with).

## Saved waveforms

The file browser for the waveforms that SAVE WAVE writes (files in `waveforms`). Open one to see it on the scope
screen, with its measurement cards. The Frequency response CSV files are not listed here. Reference
traces can be loaded at power-on (Settings > Files > Reference traces at power-on).

## Settings

The Settings row opens a fold-out:

- **Screen brightness** and **Grid brightness**: sliders beside the fold-out.
- **Time and date**: only with a DS3231 clock module fitted.
- **Other settings**: opens the Settings screen.

The Settings screen is a full page with Back at the top right. Each row shows its value on the right. A green value is
in use, grey is off or not available, amber needs attention.

| Group | Row | Values |
|---|---|---|
| Display | Screen brightness | 0 to 100 %, - / + in steps of 5 |
| Display | Grid brightness | 0 to 100 %, - / + in steps of 5 |
| Controls | File message timeout | wait for a tap, or 0.7 s |
| Controls | Cursors | move together, or move freely |
| Controls | Auto setup | improved, or stock (the Scope's AUTO SET) |
| Files | Stamp screenshots with | time, file name or nothing |
| Files | Reference traces at power-on | loaded, or not loaded |
| Clock | Clock | shown, not used, or no clock module |
| Clock | Time and date | opens a page with Hour, Minute, Day, Month, Year; each change is written to the clock module at once |
| Start-up | At power-on | Open firmware; Boot menu, then open firmware; Boot menu, then stock firmware |

At power-on is written to the card when you tap Back, and only when it changed.

**Restore default settings** (bottom left) asks first: "Channels, trigger, time base, display and these settings go
back to their defaults. Calibration and start-up are kept."

![Settings](screenshot:settings)

## Diagnostics

Four pages, chosen with the tabs at the top: Status, Calibration, Log and Developer. They update every second. A PC
can keep working with the scope while Diagnostics shows. Back returns to the scope.

A state is a word and a colour: OK green, Check amber, Fault red, grey not available. OK means everything is normal,
Check means something to fix at some point, Fault means something is badly wrong.

The Restarts tile counts crashes only. A deliberate restart (a firmware load over FEL, Enter FEL, an update) is normal
and does not count.

| Restarts | Tile text |
|---|---|
| OK | "No crashes." and the time since power-on, for example "Up 27 min." |
| Check | An earlier run crashed: "Crashed once before this run: data abort.", "If it happens again, save a report." and the time since power-on |
| Fault | This run follows a crash since power-on: "Crashed 2 times this run: data abort at 0x80014a2c." and "Details on the Log page." |

The Log page keeps the details: the exception type, its address and the fault registers.

- **Status**: the firmware identity (version, git hash, protocol, USB serial), the FPGA line with the bitstream it
  found and its features (a bitstream other than the one this firmware is built for shows the banner instead, see
  [First run](first-run.md)), tiles for Firmware, Restarts, USB and Battery, and the calibration verdict with its
  reason. Buttons:
  Calibrate (the [wizard](calibration.md)) and Save report to card (a text file in `reports`).
- **Calibration**: per channel and range the offset centre, the volts factor, the zeros and gains of both ADC cores,
  the noise with the inputs open against its limits and the background tracking. Buttons: Calibrate, DC shift trim,
  Volts calibration, Clear calibration.
- **Log**: the event log in words, newest first, with Older events and Newest events to page through it. Also the
  counters since power-on, the last restart and the SD card state.
- **Developer**: "For firmware work. Normal use needs none of this." Enter FEL now restarts the scope into the USB
  boot loader, after a confirmation.

![Diagnostics, Status page](screenshot:diagnostics)

![Diagnostics, Calibration page](screenshot:diagnostics-calibration)

Clear calibration is red and asks first. It clears the zeros and gains and keeps the volts factors; readings use
defaults until you calibrate again.

## USB drive

Makes the SD card a USB drive on the PC. The screen says "The SD card is now a USB drive on the PC." PC control (MCP)
is disconnected while it shows. Eject the drive on the PC before you tap Back, at the top right as on the other
screens. Back with the drive still mounted shows "Not allowed!". Back returns to where you opened it: the menu, or the
FPGA mismatch notice.

## About the screenshots

The pictures on this site are read from the scope's own screen over USB by `tools/screenshots.py`, so they can be
taken again whenever the firmware changes. A page that shows "Screenshot pending" is waiting for its picture.
