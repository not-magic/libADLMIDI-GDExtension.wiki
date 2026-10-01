# AudioStreamPlaybackMIDISequencer

**Inherits:** `AudioStreamPlaybackResampled`

Plays live, scheduled MIDI messages through an OPL3 synthesizer.

## Description

The **AudioStreamPlayback** type instantiated by [AudioStreamMIDISequencer](./AudioStreamMIDISequencer). Unlike [AudioStreamPlaybackMIDI](./AudioStreamPlaybackMIDI), it plays no fixed song — instead it's a live OPL3 synthesizer driven directly through [note_on](#method-note_on), [note_off](#method-note_off), [controller_change](#method-controller_change), [pitch_bend](#method-pitch_bend), and the other methods below.
Every method takes a _time_ argument: the audio frame (not seconds) at which the message should take effect, in the same units as [current_time](#member-current_time). A message scheduled before the current frame is discarded and logs an error instead of being applied immediately. Pass [current_time](#member-current_time) as the time to act right away, or a larger value to schedule ahead.

```gdscript
var playback := player.get_stream_playback() as AudioStreamPlaybackMIDISequencer
playback.note_on(playback.current_time, 0, 60, 100)
playback.note_off(playback.current_time + 22050, 0, 60) # Released half a second later, at 44100 Hz.
```

## Tutorials

- [ADLMIDI GDExtension](https://github.com/not-magic/libadlmidi-gdextension)

## Properties

| Type | Name | Default | Description |
|------|------|---------|-------------|
| `int` | <a name="member-current_time"></a>current_time | `0` | The current playback position, in audio frames. Pass this (or a larger value) as the `time` argument to [note_on](#method-note_on) and the other scheduling methods to act now or in the future. |

## Methods

<a name="method-channel_after_touch"></a>
### `void channel_after_touch(int time, int channel, int value)`

Schedules a channel pressure (aftertouch) message at _time_, applying _value_ to every currently sounding note on _channel_.

<a name="method-controller_change"></a>
### `void controller_change(int time, int channel, int controller, int value)`

Schedules a MIDI Control Change message at _time_, setting controller number _controller_ to _value_ on _channel_.

<a name="method-note_after_touch"></a>
### `void note_after_touch(int time, int channel, int note, int value)`

Schedules a polyphonic key pressure (aftertouch) message at _time_, applying _value_ to _note_ on _channel_.

<a name="method-note_off"></a>
### `void note_off(int time, int channel, int note)`

Schedules a note off message at _time_, releasing _note_ on _channel_.

<a name="method-note_on"></a>
### `void note_on(int time, int channel, int note, int velocity)`

Schedules a note on message at _time_, starting _note_ on _channel_ with the given _velocity_.

<a name="method-panic"></a>
### `void panic(int time)`

Schedules an all-notes-off, silence-everything command at _time_.

<a name="method-patch_change"></a>
### `void patch_change(int time, int channel, int patch)`

Schedules a MIDI Program Change message at _time_, switching _channel_ to instrument _patch_.

<a name="method-pitch_bend"></a>
### `void pitch_bend(int time, int channel, int value)`

Schedules a pitch bend message at _time_ on _channel_. _value_ is the raw 14-bit MIDI pitch bend value, centered at `8192`.

<a name="method-reset_state"></a>
### `void reset_state(int time)`

Schedules a reset of every MIDI controller's state (pitch bend, modulation, sustain, and so on) at _time_.
