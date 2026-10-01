# AudioStreamMIDIBase

**Inherits:** `AudioStream`

Shared OPL3 synthesizer configuration for [AudioStreamMIDI](./AudioStreamMIDI) and [AudioStreamMIDISequencer](./AudioStreamMIDISequencer).

## Description

Abstract base class shared by [AudioStreamMIDI](./AudioStreamMIDI) and [AudioStreamMIDISequencer](./AudioStreamMIDISequencer), holding the optional custom WOPL bank ([bank_data](#member-bank_data)). The stream itself is read-only: the synthesizer settings are **AudioStreamPlayer** parameters, set in the Inspector or in code via **Object.set** with "parameters/{NAME}":
- `embedded_bank` (int): index of one of libADLMIDI's built-in banks; ignored if [bank_data](#member-bank_data) is set. See [get_bank_count](./AudioStreamMIDI#method-get_bank_count) and [get_bank_name](./AudioStreamMIDI#method-get_bank_name).
- `num_chips` (int): number of emulated OPL3 chips; more chips raise the polyphony limit.
- `four_op_channels` (int): four-operator channels across all chips; `-1` chooses automatically from the bank.
- `volume_model` (int): velocity scaling curve matching a specific driver or sound card.
- `emulator` (int): OPL3 emulator core (Nuked, DOSBox, Opal, YMFM, ESFMu, MAME, ...).
- `full_range_brightness` (bool): if `true`, CC74 scales over 0-127 instead of 0-64.
Parameters are read when playback starts; changing them while playing has no effect until the next play.
This class can't be instantiated directly. Use [AudioStreamMIDI](./AudioStreamMIDI) to play a MIDI file, or [AudioStreamMIDISequencer](./AudioStreamMIDISequencer) to drive the synthesizer live with no fixed song.

## Tutorials

- [ADLMIDI GDExtension](https://github.com/not-magic/libadlmidi-gdextension)

## Properties

| Type | Name | Default | Description |
|------|------|---------|-------------|
| `PackedByteArray` | <a name="member-bank_data"></a>bank_data | `PackedByteArray()` | Raw bytes of a custom WOPL instrument bank to load. Takes priority over the `embedded_bank` parameter when non-empty. |
