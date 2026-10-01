# AudioStreamPlaybackMIDIBase

**Inherits:** `AudioStreamPlaybackResampled`

Abstract base of the MIDI playback classes.

## Description

Holds the synth settings shared by [AudioStreamPlaybackMIDI](./AudioStreamPlaybackMIDI) and [AudioStreamPlaybackMIDISequencer](./AudioStreamPlaybackMIDISequencer). They mirror the **AudioStreamPlayer** parameters of the same names and are read when playback starts.

## Properties

| Type | Name | Default | Description |
|------|------|---------|-------------|
| `int` | <a name="member-embedded_bank"></a>embedded_bank | `0` | Index of the embedded instrument bank. Takes effect when playback starts. |
| `int` | <a name="member-emulator"></a>emulator | `0` | OPL3 emulator backend. Takes effect when playback starts. |
| `int` | <a name="member-four_op_channels"></a>four_op_channels | `-1` | Number of four-operator channels, or `-1` for automatic. Takes effect when playback starts. |
| `bool` | <a name="member-full_range_brightness"></a>full_range_brightness | `false` | Whether full-range brightness is enabled. Takes effect when playback starts. |
| `int` | <a name="member-num_chips"></a>num_chips | `4` | Number of emulated OPL3 chips. Takes effect when playback starts. |
| `int` | <a name="member-volume_model"></a>volume_model | `0` | Volume scaling model. Takes effect when playback starts. |
