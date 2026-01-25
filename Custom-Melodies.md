# Custom Melodies

If not explicitly disabled by the server owner, every player can upload custom melodies by **dropping a [MIDI](https://www.midi.org/) or [ABC](https://abcnotation.com/) file** in the melody screen. The later one requires internet connection to be converted.

![2025-03-08_12-27](https://github.com/user-attachments/assets/92f8ab70-2230-45b8-99d2-c9d935dba1fd)


## Where to find?
Spread over the internet, but here are some common sources:
* [NanoMIDI](https://nanomidi.net/)
* [ABC tunes](https://abcnotation.com/tunes)
* [Awesome MIDI Sources](https://github.com/albertmeronyo/awesome-midi-sources)
* [Vanilama's collection](https://github.com/Vanilama-modded/Free-Midi-Files-for-Immersive-Melodies)

## Datapack
Download the [Example Datapack](https://github.com/Luke100000/ImmersiveMelodies/raw/1.20.1/exampleDatapack.zip) and replace the example file with your custom MIDIs.
* You can use directories to manage larger collections
* You cannot use ABCs here, only MIDI. Technical limitations, but you may use my [online converter](https://api.conczin.net/convert/midi).
* Make sure to stay conform to the Minecraft Identifier syntax, that is only lower case abc, numbers and underscore should be used.

## Why internet access?
Immersive Melodies only supports MIDI, ABC files are converted via a server. The server does not store your files.

## Why doesn't the full melody play?
Some midis contain all instruments at once, which, when played back on e.g., only a piano, sounds horrible.
Those are called tracks.
Immersive Melodies does its best to pick the best track, but might be wrong.
Click the sheet icon to manually select tracks.

## Why no MP3, OGG, etc?
The point of Immersive Melodies is melodies. MIDI (or ABC) contains individual notes, which can be played on every instrument, in a compact format. With melodies being only a fraction in size, it is also not a burden for servers.

### But I want to!
You can use audio-to-MIDI converters, e.g. [Basic Pitch](https://basicpitch.spotify.com/), but the quality will suffer.

## Melody Names and Translations

If the file name is not enough (non-Latin characters or language-specific translations), use the localization key `immersive_melodies.melodies.<file_name>` to translate.

```json
  "immersive_melodies.melodies.drunken_sailor": "What Shall We Do with the Drunken Sailor?",
```