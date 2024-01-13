Welcome to the skysongbuilder wiki!

# FAQ

## Section 1 - The Configuration File

### How do I edit the configuration file?
The first step to using SkySongBuilder is to create the configuration file. Now there are many options provided by SkySongBuilder for maximum customizability, but you will generally be using only a few of these.

**Here's a quick-start guide**:
1. Extract the `bgm.swd` file from your EoS ROM. Put it somewhere and set set `mainbank` to point to it. **Importantly, always make a copy of the original clean `bgm.swd` file and set this option to point to the copy; this is to avoid the build-up of samples.** See [How do I extract the bgm.swd file?](#how-do-i-extract-the-bgmswd-file) if you're not sure how to do this.
2. Add your soundfonts into `soundfonts` like so (*only if you are using the in-engine song building feature*):
```yaml
soundfonts:
  A name for the soundfont: the/path/to/the/soundfont
  Multiple soundfonts can be added: the/path/to/the/second/soundfont
```
3. Add your songs into `songs` like so:
```yaml
songs:
  # In-engine examples:
  A name for the song:
    i: 1
    mid: The path to the midi file for the song
    uses: [The name you gave to the soundfont]    # Inside `uses`, specify the soundfonts used by that specific song using the soundfont name you set earlier.
  A second song:
    i: 2
    mid: 2_B_SYS_MENU.mid
    uses: [The name you gave to the soundfont, Multiple soundfonts can be added]
  # Streamed:
  A name for the streamed song:
    i: 3
    raw: The path to the audio file (most common audio formats are supported, but if there's ever a format that SkySongBuilder can't read, re-export the audio file as a WAVE file through Audacity first)
    loop_point: 100000    # Loop start position in samples. If you omit this option, the song is not looped.
    formats: [Wav4BitAdpcmNDSPlanarStereoLooped]    # This is what you would want for stereo music. See the options dictionary below or the example configuration for other options.
    dsp:
      adpcm_block_size: 16377    # Default is good
      resample_at: 32728    # Streamed songs must be resampled to a sample rate lower than 32728Hz since that's the highest supported by the Nintendo DS's sound chip.
    flags: SND_STREAM    # Default is good, required for playback using the patch
```

For more details about what each entry in the configuration file does, take a look at [the dictionary down below](#i-wanna-know-more-about-what-each-of-these-options-do), or alternatively, the [example configuration file here](https://github.com/adakite1/skysongbuilder/blob/master/soundtrack.yml) and specifically at the comments on each line.

You can build as many songs as you'd like by adding more and more entries into this file! **In fact, it's recommended that you use one really big config file to build all of your songs**, because SkySongBuilder's optimizations work best when it can optimize across the entire soundtrack.

### How do I extract the `bgm.swd` file?

The easiest way is to use [DSLazy](https://www.romhacking.net/utilities/793/). After downloading it:
1. Open the file picker and choose your ROM.<br/>
![image](https://github.com/adakite1/skysongbuilder/assets/88466388/a8c16742-c62b-4764-8a77-6752cbac63e7)
2. Click on "nds unpack".
3. The folder with all the unpacked files should pop up!
4. From here, go to `data > SOUND > BGM`, and you'll find the `bgm.swd` file there. **This is also where all the individual songs are!**

### How do multiple soundfonts work? Can I specify which preset from which soundfont I want to use in the MIDI?

MIDI doesn't include the built-in ability to specify which soundfont to use for a specified bank/program number, so you can't pick presets from soundfonts arbitrarily. The feature is currently similar to how most soundfont players implement multiple soundfonts, basically, whenever there's a bank/program that is needed by a track, SkySongBuilder will look through the list of soundfonts one by one, and the first soundfont containing the preset will be used.

### I wanna know more about what each of these options do!

OK here we go:
- `outputdir: ./out` (*path to any folder, existing or not*)<br/>
This is pretty straightforward, it's where SkySongBuilder will output your final music files that you can use in-game!
- The `dsp:` section contains configuration options related to the audio processing.
  - `resample_threshold: 22050` (*integer*)<br/>
As you make more songs, you'll start noticing the memory limit of the Nintendo DS, and how you can't put as many samples that you would like in memory for each track. For reference, most built-in tracks use only 2 or 3 samples per preset! This is then what you should also aim for, but there are also other things that can be done to conserve memory that are hard to do manually that SkySongBuilder will help with. One of those things is the sample rate of the samples.

    **What is Sample Rate?**
      - Digital audio is a series of measurements taken over time of air pressure represented as numbers. Sample Rate is how often to take these measurements. 44,100Hz sample rate means the audio file contains 44,100 samples in one second. You might also realize though that this means a higher sample rate means more space taken.

    SkySongBuilder has a built-in feature to reduce sample rate; this is one of those ways you can conserve memory space easily, a good first-step to try when you hit memory problems. The `resample_threshold` specifies the threshold at which SkySongBuilder will determine if a sample needs resampling or not: if a sample has a sample rate above this threshold, it will lower the sample rate.

    **Note:** Memory restrictions do not apply for streamed songs, but keep in mind that streamed songs will take up around 1/3 of the total sound memory of the game, which you should keep in mind when using BGM2 to playback in-engine songs at the same time. This is not something special that happens for streamed songs, playing two in-engine tracks at once can also potentially cause the game to run out of memory allocated for sound.
  - `resample_at: 22050` (*integer*)<br/>
Continuing on `resample_threshold`, `resample_at` sets the sample rate to resample to if a sample has a sample rate that's above the threshoold.

  - `adpcm_encoder_lookahead: 3` (*integer from 0-8*)<br/>
Another way that SkySongBuilder can help you cut down on memory usage is by converting 16-bit PCM samples to 4-bit ADPCM. This leads to a 4-fold decrease in file size. This option in particular is one provided by the encoder, and a higher value will allow it to look further ahead into future samples to encode audio files more accurately, since ADPCM doesn't encode sample values, but encodes the differences between adjacent ones (which is why it can save space so much). A practical way to understand this option is that the higher it is, the better, but also the higher it is, the slower. Keep this as the default when you're composing and testing, then change it to 6 when releasing, and go take a nice long break.

  - `adpcm_block_size: 16377` (*integer 1 greater than a multiple of 8*)<br/>
Another, more advanced, setting related to ADPCM compression, this applies only to streamed songs where ADPCM audio is split into blocks of independently decodable data. This allows for streaming long files while maintaining quality. The setting specifies the **number of samples to pack into ADPCM blocks,** which is why it has the restriction on it that it has to be 1 greater than a multiple of 8; this way when the block is converted into ADPCM, it gets neatly packed into good byte-aligned chunks. The default of 16377 creates ADPCM blocks of length 8192 bytes (or 0x2000 bytes).
- `mainbank: bgm.swd` (*path to a file, must exist*)<br/>
If you've opened the `data > SOUND > BGM` folder before, you might have seen what the music files in EoS look like: there's the `bgm.swd`, and then there's the `bgm0001.swd/bgm0001.smd`, `bgm0002.swd/bgm0002.smd`, ... and so on. The way it works is that all the actual sample *data* is placed inside `bgm.swd` which is the main bank. This is genius, because then you won't need to include the same sample twice for songs that use the same instruments! However this also means that in order for SkySongBuilder to not break the whole built-in soundtrack, it needs the original clean `bgm.swd` as a "base" of sorts to keep adding samples into!<br/>
**When setting this, always make a copy of the original clean `bgm.swd` file and set this to point to the copy; this is to avoid the build-up of samples.**
- `decoupled: false` (*boolean true/false*)<br/>
Remember how all the samples are placed in the shared main bank file `bgm.swd`? Well, DSE supports not doing that too! In this mode, all the samples are placed into each track's own `bgm####.swd` files directly, which has the benefit of portability. Keep in mind that enabling this **will make your ROM size bigger since duplicate instruments cannot share samples between different songs.** You'll also still need to set `mainbank`, as it is crucial to a lot of the internal processes of SkySongBuilder.

  **A Brief Note on an Edge Case**

    - There are slightly harder memory restrictions that apply when `decoupled` is enabled and the samples are stored in each track's SWD files. The way to think about the difference is that while for the main bank, the samples just need to fit into the RAM, for decoupled SWD files, the entire SWD file needs to fit in the RAM. The technical explanation is that while main bank files are read partially to save space, track SWD files are read in their entirety by the function call at 020199d8(us) inside `PlayBGM`, and for larger files, this crashes the system.

- `sample_rate_adjustment_curve: 1` (*integer from 1-3*)<br/>
If you have a 44,100Hz audio file and play it back two times fast, the pitch goes up by an octave, since all frequencies are now twice as frequent! Since samples can be any sample rate but has to be played back at the NDS's internal sample rate of around 32,768Hz, if no pitch adjustments are made, the final song will sound very weird indeed. An interesting tidbit about DSE is that this sample-rate based pitch adjustment is not done in code, but done beforehand as tuning values, and placed in the audio files. SkySongBuilder provides a few different ways to calculate the sample-rate adjustment necessary, and here's a description of each one. Bare in mind that the default 1 is good, so only change it if you are feeling experimental.
  - 1 - The ideal sample correction curve for a fixed 32728.5Hz hardware output rate
  - 2 - A discrete lookup table based on the original EoS main bank (all samples must have or be converted to a sample rate matching one of the entries in this [lookup table](https://github.com/adakite1/dse/blob/0c814ae87ca82ff587c7a4db86c01c74f51ed2e2/src/swdl.rs#L1173)!)
  - 3 - A fitted curve based on the original EoS main bank

- `pitch_adjust: 0` (*signed integer*)<br/>
A global pitch adjustment value in cents.

- `flags: # WAVI_POINTER_EXTENSION | PRGI_POINTER_EXTENSION` (*bitflags*)<br/>
**These are advanced options, use with care. Leave it as it is for normal usage.** These flags can be set using standard bitflag syntax.
**Available flags:**
  - **`WAVI_POINTER_EXTENSION`**
This flag extends the 16-bit pointers used by the sample bank WAVI chunks to use 32-bit pointers instead. Only generated files are modified, input swd files can have either, and SkySongBuilder will read them accordingly.<br/>
**Effects:** Increases the number of samples allowed in each bank file to around 65,535 samples (theoretical, untested). (applicable to the massive main bank)<br/>
**Requirements:** The [MoreSamplesAndPresets](https://github.com/adakite1/Asm-patches/tree/master/MoreSamplesAndPresets) patch (requires ExtraSpace)
  - **`PRGI_POINTER_EXTENSION`**
This flag extends the 16-bit pointers used by the sample bank PRGI chunks to use 32-bit pointers instead. Only generated files are modified, input swd files can have either, and SkySongBuilder will read them accordingly.<br/>
**Effects:** Increases the number and size of presets allowed in each bank file.<br/>
**Requirements:** The [MoreSamplesAndPresets](https://github.com/adakite1/Asm-patches/tree/master/MoreSamplesAndPresets) patch (requires ExtraSpace)

- The `soundfonts:` section then contains a list of soundfonts you wanna use, and the `songs:` section then contains the actual songs! 

### How do I use the configuration file?

Once you've finished making the configuration file, download the latest release [here](https://github.com/adakite1/skysongbuilder/releases), and run the exe in the **same folder** as the configuration file!

### Where/what are the resulting files?

They will all be in the folder you specified in `outputdir`, which by default is just a folder named "out" in the same folder as the exe.<br/>
SkySongBuilder creates the following files:
- `bgm.swd`: The **new** main bank for the entire game. **None of the samples used for the base game music are removed! So the entire built-in soundtrack will still play after you replace the old main bank in your ROM.** *(Note: will not be output if you set `decoupled` to true)*
- `bgm####.swd/bgm####.smd pairs`: These are the files for the individual songs. The `i` you specify for a song in the config will replace the `####` part.
- `bgm####_left.wav/bgm####_right.wav pairs`: These are the encoded audio files for the individual streamed songs. Like before the `i` you specify for a song in the config will replace the `####` part. Since these wave files are encoded in the IMA-ADPCM format, you can't play it back using the built-in media player inside of Windows; however you can actually listen to these files in supported players like VLC or mpv.

**Note that swd and smd files are also generated for any streamed songs! This allows the assembly patch to preserve the built-in music engine, allowing the engine to keep doing its thing while the streamed song plays on the side.**

### The configuration file was not found
The configuration file needs to be named `soundtrack.yml`. Also, make sure you are running SkySongBuilder from the same folder as the configuration file!

### A file was not found
**Here are some things to keep in mind for writing paths which might be why the path isn't being read as you intended it to:**<br/>
- If there's just a filename or if it starts with a `./` (e.g. `bgm.swd` or `./bgm.swd`), it means it's a file in the current folder (the same folder as the config file).<br/>
- You can also point to any file on your computer with a full path, such as `C:/Users/user/Downloads/file.sf2` or `C:\Users\user\Downloads\file.sf2` or `/home/user/file.sf2`

## Section 2 - MIDI

### What are the limits and requirements?

You must have less than 16 channels in the MIDI, and only 16 voices can be active at a time!

**What's a voice?**
- A single sample playing on the hardware is a voice. If you have 5 samples playing on the hardware at one time, then we say that there are "5 voices active". Keep in mind that a sample *could* still be playing when you thought it must have ended already, if, for example, you set a really high release! **This is important to keep in mind because the number of MIDI notes being pressed might not match the number of voices playing.**

You also need to set MIDI Bank Select/Program Change messages to tell SkySongBuilder which Soundfont presets you're using (see [What are MIDI Bank Select/Program Change messages?](#what-are-midi-bank-selectprogram-change-messages)).

And finally if you'd like your track to loop, you also need to add a MIDI marker named "LoopStart" at the position where you would like the track to loop back to once its finished playing! (Optional) (See [How do I loop?](#how-do-i-loop))

SkySongBuilder might not work for in-engine tracks if any of the above is missing!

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

Set a MIDI marker with the name "LoopStart" where you want the song to loop back to once it finishes playing. Note that **there's no loop end in DSE,** so MIDI files will just loop when the files end.

## Section 3 - Soundfonts

### 

## Section 4 - Streamed

Before moving on to the ROM patching process, first you will need to turn your music files into a format supported by the music streaming patch. To do this, see [Section 1 - The Configuration File](#section-1---the-configuration-file). The process is very similar to how in-engine music is configured and built.

### I've generated the music files, how do I use them?

There's a few things you need to do on the ROM's side to make these files work since streamed music functionality isn't built into the game. Here's a step-by-step guide:

1. Apply the `ExtraSpace` patch<br/>
   You can do this through SkyTemple as usual through the ASM patches section.

2. Apply the `FifoHooks` patch<br/>
   The new music streaming patch utilizes the arm7 sub-processor for decoding so that the game can continue to run smoothly while the sub-processor chugs away at decoding in real-time. This patch helps the game's main arm9 processor in communicating with the arm7.<br/>
   The patch can be found here: https://github.com/adakite1/Asm-patches<br/>
   ~~**Important: Do not use the skypatch!** Skypatches do not support arm7 patching at the moment, so the skypatch is there for when SkyTemple gains support for arm7 patching only.<br/>
   Since the skypatch cannot be used atm, this patch must be applied in the traditional way through [`armips`](https://github.com/Kingcom/armips). If you don't know how to do this, see [How do I apply a patch manually using armips?](#how-do-i-apply-a-patch-manually-using-armips).~~
   **Update: SkyTemple Versions 1.6+ adds support for arm7 binary patching, the skypatch can now be used directly on all 3 game editions. The next patch after this still requires manual patching as per [How do I apply a patch manually using armips?](#how-do-i-apply-a-patch-manually-using-armips) through [`armips`](https://github.com/Kingcom/armips).**

3. Apply the music streaming patch<br/>
   You can find this patch under #community-patches inside of the SkyTemple discord server.<br/>
   **Note: The patch requires ExtraSpace and patches Overlay 36! Make sure to follow the additional instructions for overlay patching. See [How do I apply a patch manually using armips?](#how-do-i-apply-a-patch-manually-using-armips) for how to do the patch.**

### How do I apply a patch manually using `armips`?

***Always back-up your ROM when you're patching! That way there's always a clean point of recovery if anything goes wrong!!*
1. Unpack the ROM using dslazy. (see [How do I extract the bgm.swd file?](#how-do-i-extract-the-bgmswd-file) It's the same steps except you can stop once it's past the extraction part)<br/>
   [Alternatively] On macOS and Linux where dslazy isn't available, follow [these instructions](https://github.com/UsernameFodder/pmdsky-debug/blob/master/docs/ghidra-setup.md#ndstool-macos-linux-any-other-nix-environment).
2. In the unpacked directory, you should see the `arm7.bin` and `arm9.bin` files.
  - If the patch you are applying requires patching an overlay, copy the required overlay files from the `overlay` directory into the same place where the `arm7.bin` and `arm9.bin` files are. (**If the patch you are applying uses `ExtraSpace`, then Overlay 36 must be patched!**)
  - While most patches that use Overlay 36 write into their assigned areas, some patches write into the common area which starts at `0x23D7FF0` (on all editions). When applying these patches, make sure that the patch does not overwrite other ASM already patched into the same locations!
3. Copy all the files of the asm patch into this folder. Importantly, the main patch should be in the same directory as the arm9 and arm7 binaries that are to be patched.
4. [Only if this file exists. If not, the patch creator might have a different mechanism for region selection, or the patch might be single region only] Open the `regionSelect.asm` file, which should now also be in the same folder as the binaries, in a text editor. At the top you will find a line that says `_REGION equ "US"`. Change "US" here to your ROM's region. Supported regions are "US", "EU", and "JP".
5. Download the latest version of armips from https://buildbot.orphis.net/armips/.
6. Extract, then move the `armips.exe` file into the directory where the `arm7.bin` and `arm9.bin` files are.
7. Open a PowerShell or Terminal window inside of that same directory. If you don't know how to do this, see [How do I open PowerShell or the Terminal inside of a directory? How do I run an executable in that directory?](#how-do-i-open-powershell-or-the-terminal-inside-of-a-directory-how-do-i-run-an-executable-in-that-directory).
8. Type `./armips.exe <name of the patch file>` on Windows or `./armips <name of the patch file>` on macOS or Linux.
9. If it doesn't show any errors, continue.
10. Now, if this patch involved patching any overlay files, move the overlay files back into the `overlay` folder, overwriting the originals.
11. The patching is done but we need to build a new `nds` rom with those patched files inside. Go back to where you had the `dslazy` executable, in the same folder you should also see `ndstool.exe`. Copy that into the folder with all the patching happening.
12. Back inside of the PowerShell or Terminal window, type `.\ndstool -c <name for patched rom file>.nds -9 arm9.bin -7 arm7.bin -y9 y9.bin -y7 y7.bin -d data -y overlay -t banner.bin -h header.bin` and hit enter, changing the angle bracket values to your own.
13. Now, a brand new ROM should be present in the directory with the name you've specified. The patching is complete.

### How do I open PowerShell or the Terminal inside of a directory? How do I run an executable in that directory?

- **Windows 10/11:** See [this tutorial](https://www.youtube.com/watch?v=bgSSJQolR0E). Once you have the command prompt or PowerShell open inside the folder where you have an executable, type `./name_of_executable_file.exe` and hit enter.
- **macOS:** Open the `Terminal` app, and then type `cd ` (with a space at the end) (do not hit enter!). Drag the folder you want the Terminal to be in into the Terminal window, this will automatically fill in the path to that folder into the terminal window. Now hit enter to change directories into the directory. Then type `./name_of_executable_file` and hit enter.
- **Linux:** You know the drill.

## Section 5 - In-game & In SkyTemple

### I've added the music files into my ROM, but it's showing me a black screen!

A black screen is an indication that the memory limit has been reached! Try setting [the `resample_threshold` and the `resample_at` parameters](#i-wanna-know-more-about-what-each-of-these-options-do), or if you have to degrade the audio quality too much to make it work with that, try manually using less samples by removing some notes.

### I've added the music files into my ROM, but `bgm_Play(####);` isn't working for me!

You might be using a bgm number greater than 201! In that case, you will need to apply Adex's `PlayMoreBgm` patch here: https://github.com/Adex-8x/jam-patches/blob/master/strung-up-by-sketches/PlayMoreBgm.skypatch

## Bug reporting

This is a very large piece of software with many moving parts, and so bugs can sometimes slip by despite my best efforts. If you find any bugs, reporting it here with details necessary for me to reproduce them helps immensely in helping me eliminate them!

**General (including streamed music)**
  1. Head to https://github.com/adakite1/skysongbuilder/issues and create a new issue as usual.

**In-engine music sound differences**
  1. Confirm that with a specific combination of sf2, midi, and soundtrack.yml files, the note pitch, note length, timbre, automation, or other musical element sound correct in an sf2 player (standards are VirtualMIDISynth, FluidSynth, and BassMIDI without any DAW intervention) but sound incorrect in SkySongBuilder.
  2. Head to https://github.com/adakite1/skysongbuilder/issues and create a new issue with a description of the mismatch, with a recording of the correct and incorrect playback.