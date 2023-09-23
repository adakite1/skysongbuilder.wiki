Welcome to the skysongbuilder wiki!

# FAQ

## Section 1 - The Configuration File

### How do I edit the configuration file?
For details about what each entry in the configuration file does, take a look at the [example](https://github.com/adakite1/skysongbuilder/blob/master/soundtrack.yml) here, and specifically at the comments on each line. But in general, here's how to get started:
1. Extract the `bgm.swd` file from your EoS ROM. Put it somewhere and set `mainbank` to point to it. **Importantly, always make a copy of the original clean `bgm.swd` file and set this to point to the copy; this is to avoid the build-up of samples.** See [How do I extract the bgm.swd file?](#how-do-i-extract-the-bgmswd-file) if you're not sure how to do this.
2. Add your soundfonts into `soundfonts` like so:
```yaml
soundfonts:
  A name for the soundfont: the/path/to/the/soundfont
  Multiple soundfonts can be added: the/path/to/the/second/soundfont
```
3. Add your songs into `songs` like so:
```yaml
songs:
  A name for the song:
    i: 1
    mid: The path to the midi file for the song
    uses: [A name for the soundfont]
  A second song:
    i: 2
    mid: 2_B_SYS_MENU.mid
    uses: [A name for the soundfont, Multiple soundfonts can be added]
```
Inside `uses`, specify the soundfonts used by that specific song using the soundfont name you set earlier.

You can build as many songs as you'd like by adding more and more entries into this file! **In fact, it's recommended that you use one really big config file to build all of your songs**, because SkySongBuilder's optimizations work best when it can optimize across the entire soundtrack.

### How do I extract the `bgm.swd` file?

The easiest way is to use [DSLazy](https://www.romhacking.net/utilities/793/). After downloading it:
1. Open the file picker and choose your ROM.<br/>
![image](https://github.com/adakite1/skysongbuilder/assets/88466388/a8c16742-c62b-4764-8a77-6752cbac63e7)
2. Click on "nds unpack".
3. The folder with all the unpacked files should pop up!
4. From here, go to `data > SOUND > BGM`, and you'll find the `bgm.swd` file there. **This is also where all the individual songs are!**

### I wanna know more about what each of these options do!

\~I'm... \*sniffle\* so glad you said that\~ OK here we go:
- `mainbank: bgm.swd` (*path to a file, must exist*)<br/>
If you've opened the `data > SOUND > BGM` folder before, you might have seen what the music files in EoS look like: there's the `bgm.swd`, and then there's the `bgm0001.swd/bgm0001.smd`, `bgm0002.swd/bgm0002.smd`, ... and so on. The way it works is that all the actual sample *data* is placed inside `bgm.swd` which is the main bank. This is genius, because then you won't need to include the same sample twice for songs that use the same instruments! However this also means that in order for SkySongBuilder to not break the whole built-in soundtrack, it needs the original clean `bgm.swd` as a "base" of sorts to keep adding samples into!<br/>
**When setting this, always make a copy of the original clean `bgm.swd` file and set this to point to the copy; this is to avoid the build-up of samples.**
- `outputdir: ./out` (*path to any folder, existing or not*)<br/>
This is pretty straightforward, it's where SkySongBuilder will output your final music files that you can use in-game!
- `decoupled: false` (*boolean true/false*)<br/>
Remember how all the samples are placed in the shared main bank file `bgm.swd`? Well, DSE supports not doing that too! In this mode, all the samples are placed into each track's own `bgm####.swd` files directly, which has the benefit of portability. Keep in mind that enabling this **will make your ROM size bigger since duplicate instruments cannot share samples between different songs.** You'll also still need to set `mainbank`, as it is crucial to a lot of the internal processes of SkySongBuilder.
- The `dsp:` section then contains configuration options related to the sample processing.
  - `resample_threshold: 22050` (*integer*)<br/>
As you make more songs, you'll quickly learn 
  - b

### How do I use the configuration file?

Once you've finished making the configuration file, download the latest release [here](https://github.com/adakite1/skysongbuilder/releases), and run the exe in the **same folder** as the configuration file!

### Where/what are the resulting files?

They will all be in the folder you specified in `outputdir`, which by default is just a folder named "out" in the same folder as the exe.<br/>
You should see the following files:
- `bgm.swd`: The **new** main bank for the entire game. **None of the samples used for the base game music are removed! So the entire built-in soundtrack will still play after you replace the old main bank in your ROM.** *(Note: will not be output if you set `decoupled` to true)*
- `bgm####.swd/bgm####.smd pairs`: These are the files for the individual songs. The `i` you specify for a song in the config will replace the `####` part.

### The configuration file was not found
The configuration file needs to be named `soundtrack.yml`. Also, make sure you are running SkySongBuilder from the same folder as the configuration file!

### A file was not found
**Here are some things to keep in mind for paths:**<br/>
- If there's just a filename or if it starts with a `./` (e.g. `bgm.swd` or `./bgm.swd`), it means it's a file in the current folder (the same folder as the config file).<br/>
- Full path is to a file anywhere, such as `C:/Users/user/Downloads/file.sf2` or `C:\Users\user\Downloads\file.sf2` or `/home/user/file.sf2`

## Section 2 - MIDI

### What are the limits and requirements?

You must have less than 16 channels in the MIDI, and only 16 voices can be active at a time!

**What's a voice?**
- A single sample playing on the hardware is a voice. If you have 5 samples playing on the hardware at one time, then we say that there are "5 voices active". Keep in mind that a sample *could* still be playing when you thought it must have ended already, if, for example, you set a really high release! **This is important to keep in mind because the number of MIDI notes being pressed might not match the number of voices playing.**

You also need to set MIDI Bank Select/Program Change messages to tell SkySongBuilder which Soundfont presets you're using (see [What are MIDI Bank Select/Program Change messages?](#what-are-midi-bank-selectprogram-change-messages)).

And finally if you'd like your track to loop, you also need to add a MIDI marker named "LoopStart" at the position where you would like the track to loop back to once its finished playing! (Optional) (See [How do I loop?](#how-do-i-loop))

SkySongBuilder might not work if any of the above is missing!

### So how do I make MIDI files?



### What are MIDI Bank Select/Program Change messages?

Each preset in a soundfont has a bank/program number as an identifier:

<img width="592" alt="Screenshot 2023-09-23 073632" src="https://github.com/adakite1/skysongbuilder/assets/88466388/124b7064-3879-4c2d-a1a0-e84c9e284f66">

MIDI Bank Select/Program Change messages are how MIDI tells the soundfont player which preset each channel should be using. Most DAW's have a functionality for doing this, which you can find information on through a quick search on Google for "midi bank select program change messages [name of music software]"

### I've found the MIDI bank select page, but what is "MSB" and "LSB"?

**In short, you'll want to change the MSB and leave the LSB as 0.**

A more technical explanation is that, in MIDI, there are two standard CC's used for bank select messages, CC0 and CC32.<br/>
Since CC values are limited in range from 0-127, historically CC0 and CC32 has been combined as `CC0*128+CC32` in order to extend the number of presets a song could use to 0-16383. This calculation is also where the MSB LSB terminology was born.

In Soundfonts however the bank number only goes up until 127 anyways, so soundfont players usually use CC0 standalone, ignoring CC32, as seen [here](https://www.fluidsynth.org/api/settings_synth.html#settings_synth_midi-bank-select) for example in FluidSynth.

### What are MIDI CC's?

You might want to change the volume, the panning, or some other parameters of a song's instruments while the song plays. Maybe you want to do a Ba-Sing-Se style panning effect? Or you want the flute to slowly get quieter. If you've used a DAW before, you might have used "automation" to do this. MIDI CC's are MIDI's version of that. Here's a [list](https://anotherproducer.com/online-tools-for-musicians/midi-cc-list/) of the most common MIDI CC's (Bare in mind that not everything on the list is supported in SkySongBuilder).

Most DAW's have a way to edit this, which you can find through a quick search on Google for "add midi cc [name of music software]"

### The Volume/Pan/Expression works, but what about Pitch Bend? What about the other CC's?

Currently, only the following CC's are handled:
- CC0 Bank Select MSB
- CC7 Volume MSB
- CC10 Pan Position MSB
- CC11 Expression MSB

### How do I loop?

Set a MIDI marker with the name "LoopStart" where you want the song to loop back to once it finishes playing.

## Section 3 - Soundfonts

### 

## Section 4 - In-game & In SkyTemple

### I've added the music files into my ROM, but it's showing me a black screen!



### I've added the music files into my ROM, but `bgm_Play(####);` isn't working for me!

You might be using a bgm number greater than 201! In that case, you will need to apply Adex's `PlayMoreBgm` patch here: https://github.com/Adex-8x/jam-patches/blob/master/strung-up-by-sketches/PlayMoreBgm.skypatch