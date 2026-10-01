# AudioStreamMIDI

**Inherits:** `AudioStreamMIDIBase`

Plays a Standard MIDI File through OPL3 FM synthesis.

## Description

An **AudioStream** that plays a Standard MIDI File through libADLMIDI's OPL3 FM synthesizer emulation, using libADLMIDI's built-in sequencer to interpret the song. It loads automatically when you [method @GlobalScope.load] a `.mid`, `.midi`, `.rmi`, `.xmi`, or `.kar` file, or can be built in code by assigning raw file bytes to [midi_data](#member-midi_data).
The resource is read-only apart from its data; it exposes metadata ([title](#member-title), [copyright](#member-copyright), [track_count](#member-track_count), [songs_count](#member-songs_count), [get_loop_start_time](#method-get_loop_start_time), ...). Beyond the synthesizer parameters inherited from [AudioStreamMIDIBase](./AudioStreamMIDIBase), it adds these **AudioStreamPlayer** parameters, read when playback starts:
- `song_number` (int): which song to play in a multi-song file (typically XMI); `-1` mixes every song's tracks together.
- `loop_enabled` (bool): if `true`, loops using the file's `loopStart`/`loopEnd` tags, if present.
- `loop_count` (int): times to loop when looping is enabled; `-1` loops forever.
Multiple **AudioStreamPlayer**s can play the same [AudioStreamMIDI](./AudioStreamMIDI) resource at once; each playback gets its own independent synthesizer state.

## Tutorials

- [ADLMIDI GDExtension](https://github.com/not-magic/libadlmidi-gdextension)

## Properties

| Type | Name | Default | Description |
|------|------|---------|-------------|
| `String` | <a name="member-copyright"></a>copyright | `""` | Copyright text from the MIDI file. Read-only. |
| `PackedByteArray` | <a name="member-midi_data"></a>midi_data | `PackedByteArray()` | Raw bytes of the Standard MIDI File to play. Set automatically when loading a `.mid` file; can also be assigned directly. |
| `int` | <a name="member-songs_count"></a>songs_count | `0` | Number of songs in the loaded file. Read-only. |
| `String` | <a name="member-title"></a>title | `""` | Music title from the MIDI file. Read-only. |
| `int` | <a name="member-track_count"></a>track_count | `0` | Number of tracks in the loaded file. Read-only. |

## Methods

<a name="method-get_bank_count"></a>
### `int get_bank_count() static`

Returns the number of instrument banks built into libADLMIDI, for use with [embedded_bank](./AudioStreamMIDIBase#member-embedded_bank).

<a name="method-get_bank_name"></a>
### `String get_bank_name(int index) static`

Returns the display name of the built-in instrument bank at _index_.

<a name="method-get_loop_end_time"></a>
### `float get_loop_end_time() const`

Returns the loop end position in seconds, or `-1` if the file has no `loopEnd` tag.

<a name="method-get_loop_start_time"></a>
### `float get_loop_start_time() const`

Returns the loop start position in seconds, or `-1` if the file has no `loopStart` tag.

<a name="method-get_track_title"></a>
### `String get_track_title(int index) const`

Returns the title of the track at _index_.
