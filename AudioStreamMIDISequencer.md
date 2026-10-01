# AudioStreamMIDISequencer

**Inherits:** `AudioStreamMIDIBase`

A live, code-driven OPL3 synthesizer with no fixed song.

## Description

An **AudioStream** with no fixed song: a live OPL3 synthesizer driven entirely from code, for procedurally generated music. Beyond the synthesizer parameters inherited from [AudioStreamMIDIBase](./AudioStreamMIDIBase) (`num_chips`, `emulator`, ...), it adds nothing of its own — actually playing notes is done through the [AudioStreamPlaybackMIDISequencer](./AudioStreamPlaybackMIDISequencer) instance it produces.

```gdscript
var stream := AudioStreamMIDISequencer.new()
player.stream = stream
player.play()

var playback := player.get_stream_playback() as AudioStreamPlaybackMIDISequencer
playback.note_on(playback.current_time, 0, 60, 100) # Channel 0, middle C, velocity 100.
```

## Tutorials

- [ADLMIDI GDExtension](https://github.com/not-magic/libadlmidi-gdextension)
