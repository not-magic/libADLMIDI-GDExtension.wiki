# AudioStreamPlaybackMIDI

**Inherits:** `AudioStreamPlaybackResampled`

Playback instance for an [AudioStreamMIDI](./AudioStreamMIDI).

## Description

The **AudioStreamPlayback** type instantiated by [AudioStreamMIDI](./AudioStreamMIDI). Each instance owns its own libADLMIDI player and plays the parent stream's [midi_data](./AudioStreamMIDI#member-midi_data) through libADLMIDI's built-in sequencer, so the same [AudioStreamMIDI](./AudioStreamMIDI) resource can be played back concurrently, and independently, by more than one **AudioStreamPlayer**.
You don't create this directly; it's returned by **AudioStreamPlayer.get_stream_playback** after assigning an [AudioStreamMIDI](./AudioStreamMIDI) to the player's stream and starting playback.

## Tutorials

- [ADLMIDI GDExtension](https://github.com/not-magic/libadlmidi-gdextension)

## Methods

<a name="method-get_song_length"></a>
### `float get_song_length() const`

Returns the total length of the song in seconds, matching **AudioStream.get_length**.

<a name="method-is_at_end"></a>
### `bool is_at_end() const`

Returns `true` if playback has reached the end of the song. Only meaningful once the `loop_enabled` parameter is `false`, or after looping has exhausted the `loop_count` parameter.
