# v0.1 bench bring-up

The timing targets below are acceptance criteria. The measurement cells are open until hardware is available.

## Mechanical and power

1. Print the [keybed template](mechanical/keybed-print-1to1.svg) at 100%. Measure the 50 mm bar. Test adjacent key clearance, guide pivots and travel on a small mock-up. Move one magnet over a sensor at the planned height and polarity. Check that the gap gives usable signal at both gates without saturating.
2. Dry-fit the Samtec header and socket on supported, coplanar boards. Check that the edge gap provides full insertion, that no housing hits a PCB edge, and that the physical key blocks an incorrect orientation. Check pin mapping and both supply rails with an unpowered continuity meter. Keep the dock powered off while it is moved.
3. Bring up the mainboard on a current-limited 5 V supply. Check VBUS, 3V3 and 3V3A. Use the detached mainboard for USB DFU. Hold BOOT, tap RESET, then release BOOT. Check USB DFU with both USB-C plug orientations and confirm SWD can identify and program the MCU.
4. Check the OLED, encoder, and MIDI output with a Type A adapter or receiver. Bring up one Hall sensor per bank before installing or exercising all 45. On full load, measure USB input current, keybed 3V3 at TP2, and regulator case temperature after reaching a steady temperature. Record ambient temperature and the display pattern. The 250 mA regulator design load and 162 mA Hall-sensor budget are estimates. The 1.7 V nominal regulator drop gives about 0.43 W at 250 mA.

## Settling, scan interval, and MIDI latency

1. Use a short ground spring. Probe keybed TP7, TP8 or TP9 for the analog return and mainboard TP1 for the ADC read window. Probe a select line or capture all four at TP3–TP6 to identify the active address. For the worst-case input step, arrange two sequential addresses in one bank so one sensor is near the bottom of its range and the next near the top. Capture both transition directions.
2. Start with the firmware's 8 µs mux delay and 55.5 ADC sample cycles. Increase the delay temporarily to establish a stable reference for each key. Capture raw ADC samples with the debugger or a small RAM capture buffer and compare against the reference. Adjust delay or sample time to reach a provisional **±2 ADC counts** after accounting for repeatable noise. Test all three returns and compare a short and a long Hall trace. Use the scope to check waveform settling and the raw ADC data to check errors from sample-and-hold loading.
3. Identify one address from the select pins and measure the time between successive ADC windows for that address. Repeat while rotating and pushing the encoder and refreshing the OLED. The target is a **worst-case revisit of ≤1 ms**. The firmware scans 16 addresses and samples the three ADC inputs per address, then skips event processing for address 15. At 14 MHz, the nominal conversion time for three 12-bit samples at this setting is about 15 µs, before software overhead and the 8 µs settle wait.
4. Check a single key with the MIDI queue empty. Scope its Hall output at its sensor pad while capturing USART2 TX at PA2 or the receive side of an isolated MIDI input. Trigger where the Hall voltage falls through the 800-count threshold, approximately 0.64 V at a 3.3 V reference. Measure to the first Note On start bit. The initial target is **≤2 ms**. Three wire bytes take 0.96 ms at 31,250 baud, so separately record the message end. Report latency on chords separately because MIDI serializes their messages.
5. Check that slow, hard, and fast presses traverse both gates and release once. Hold one key while switching layouts and verify that its note-off matches the held note. Check overlapping duplicate pitches, a burst up to the 45-key population, and saturation of the transmit queue. A full queue suppresses new attacks until a fresh press and retries previously accepted note-offs to avoid stuck notes.

| Check | Target or test conditions | Measured result |
| --- | --- | --- |
| Key fit and magnet travel | Template scale, mechanism, travel, magnet dimensions and polarity | Pending |
| Dock fit and orientation | Actual connector samples, pin continuity, insertion and removal with power off | Pending |
| Rail and thermal | Full keybed, charger and OLED, ambient and regulator case temperature | Pending |
| Mux settling | Bank, step amplitude, address pair, ADC sample time and delay | Pending |
| Per-key revisit | Worst case with shared I²C UI active | Pending |
| Threshold to MIDI | First start bit and message end, empty queue | Pending |
| Chord and layout change | Chord size, held key and layout, queue stress | Pending |
