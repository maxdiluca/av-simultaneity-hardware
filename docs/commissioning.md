# Set and verify stimulus intensity and timing

## Configure the USB audio output

1. Verify [USB-A power and polarity](usb-power.md). With playback stopped, confirm the amplifier's MODE pad is near 0 V relative to ground. Select the Vention CDKHB as the playback device. Begin with low digital amplitudes and keep the participant away from the apparatus during setup.
2. On **Windows 11**, open **Settings → System → Sound** and select the USB playback device. Set its output volume to **100%**, centre balance, and turn off audio enhancements and spatial sound where available. Turn off mono audio under **Settings → Accessibility → Audio**. [Microsoft sound settings](https://support.microsoft.com/en-us/windows/hardware/audio/fix-sound-or-audio-problems-in-windows)
3. On **macOS**, open **System Settings → Sound → Output** and select the USB adapter. Set output volume to **100%** if the system exposes a slider and centre balance. Turn off **Play stereo audio as mono** under **Accessibility → Audio**. [Apple sound settings](https://support.apple.com/en-gb/guide/mac-help/mchlp2256/mac)
4. Use stereo PCM WAV at **48 kHz**. Fix the application level and mute alerts and unrelated apps. Save the calibrated digital levels in the stimulus files or experiment configuration. Recheck levels after a driver, OS or adapter change.

## Calibrate sound and light

1. Fix the speaker and LED position and orientation relative to the participant. Set the left stimulus to the desired sound pressure level using a calibrated microphone at the ear position. Record the measurement window and quantity. If the meter cannot resolve the brief burst, use a calibrated recording system or a longer reference tone with the same frequency and digital amplitude. Increase the level gradually and check for clipping. The 100 Ω series resistor limits the speaker power, so verify the attainable sound level at the actual test distance.
2. Use a fixed-phase sine burst on the right channel. **20 ms at 2 kHz** is an example for commissioning. Check the first driven half-cycle across K4 R+ minus R− and flip the digital polarity if necessary so that it is positive. Fix the frequency, starting phase, envelope and duration across units. The LED emits on the positive half-cycles. Measure the mean or integrated photodiode signal over a fixed window at a fixed distance, angle and sensor gain. Save the optical target and the matching digital amplitude.
3. For scale, **3.3 V positive peak** across K4 R+ and R− with a **1.9 V** forward drop gives about **3 mA peak** through 470 Ω. Measure across the actual resistor and divide positive peak voltage by its resistance to confirm the current. Confirm that the amplifier stays below clipping and the LED reaches the optical target. [PAM8406 datasheet](https://www.diodes.com/datasheet/download/PAM8406.pdf)

**Use a differential probe across either output pair or the LED resistor.** Connect a grounded oscilloscope's ground clip only to confirmed circuit common. Both amplifier outputs are bridged and each terminal is driven. [Oscilloscope probing guidance](https://www.tek.com/en/documents/technical-brief/floating-oscilloscope-measurements-and-operator-protection)

## Verify isolation and timing

1. Run left-only, right-only and simultaneous trials at the largest intended levels. Check for light during left-only trials and for any audible cue during right-only trials. Compare each modality's intensity and onset with its result when both are active. Check for hum and monitor the voltage at K3 and USB-A current at startup and under the largest simultaneous load. Repeat if the port, laptop or charging state changes.
2. Record the microphone at the ear position and the photodiode on the same clock. Use fixed onset criteria above the sensor noise and fix the recording gain. Repeat at nominal zero offset and with each modality leading. Define physical asynchrony as **sound onset minus light onset**. Positive values mean sound arrives later. [Photodiode and microphone timing method](https://psychtoolbox.org/docs/PsychPortAudioTimingTest)
3. Record mean and trial-to-trial standard deviation of physical asynchrony at each programmed offset. Also record adapter and amplifier IDs, software settings, digital levels, geometry, optical metric and SPL. Compare builds against the study's tolerances. Recalibrate after changes in positioning, hardware or playback settings.

The PAM8406 datasheet specifies **95 dB typical chip-level separation** at 1 kHz, 5 V and 0.5 W into 8 Ω. Measure cue leakage with the actual dongle and both loads installed. [PAM8406 datasheet, p. 4](https://www.diodes.com/datasheet/download/PAM8406.pdf#page=4)
