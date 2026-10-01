# ResourceFormatLoaderMIDI

**Inherits:** `ResourceFormatLoader`

Loads Standard MIDI Files as [AudioStreamMIDI](./AudioStreamMIDI) resources.

## Description

The **ResourceFormatLoader** that lets Standard MIDI Files be loaded directly as **AudioStream** resources. It's registered automatically by this extension and recognizes the `.mid`, `.midi`, `.rmi`, `.xmi`, and `.kar` extensions, reading the file's bytes into a new [AudioStreamMIDI](./AudioStreamMIDI).
You won't normally use this class directly; it's what makes `load("res://song.mid")` work.

## Tutorials

- [ADLMIDI GDExtension](https://github.com/not-magic/libadlmidi-gdextension)
