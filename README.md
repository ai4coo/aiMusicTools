# aiMusicTools

Makes whole songs on your own computer. Describe a style in a few words, write or paste lyrics, and
the app composes the music and sings it. Everything runs on this computer: no account, no upload.

Runs on 64-bit Windows 10 or 11 and on 64-bit Linux (Ubuntu 22.04 or later, or a similar
Debian-based system). A version for Macs with Apple silicon and macOS 14 or later will follow; it is
not on the releases page yet.

**Contents**

- [Install](#install)
- [First run: the music model](#first-run-the-music-model)
- [The window](#the-window)
- [Making a song](#making-a-song)
- [Your songs](#your-songs)
- [Settings](#settings)
- [Where things are kept](#where-things-are-kept)
- [Local API for other apps](#local-api-for-other-apps)
- [Model licenses](#model-licenses)
- [License](#license)
- [Credits](#credits)

## Install

Downloads are on the [releases page](https://github.com/ai4coo/aiMusicTools/releases).

| Computer | File |
| --- | --- |
| Mac (Apple silicon, macOS 14 or later) | `aiMusicTools-<version>-macos-arm64.dmg` |
| Windows | `aiMusicTools-Setup-<version>-vulkan-win-x64.zip` |
| Linux | `aimusictools-vulkan_<version>_amd64.deb` |

The Windows and Linux files use Vulkan, which works with any recent AMD, Intel or NVIDIA graphics
card. Some versions also come as a `cuda` file, for NVIDIA graphics cards only; it needs NVIDIA's
driver. Without a usable graphics card the app runs on the processor, which takes far longer. The
processor needs AVX2, which most have had since 2013.

**Mac:** open the `.dmg` and drag **aiMusicTools** into **Applications**. The app is signed with a Developer ID
and notarized by Apple, so macOS opens it without extra steps.

**Windows:** unzip the file, run the installer inside and approve the administrator prompt. It
installs for all users and adds Start menu and desktop shortcuts. If Windows shows a blue
"Windows protected your PC" window, choose **More info**, then **Run anyway**.

**Linux:** install the package with apt, which also installs the libraries it needs:

```
cd ~/Downloads; sudo apt install ./aimusictools-vulkan_<version>_amd64.deb
```

Installing the Vulkan or the CUDA build replaces the other. Installing a newer version keeps your
settings, models and songs.

## First run: the music model

The app comes without a model, so it cannot make songs until it has one:

1. The first start opens with the license of **ACE Music V1 Flash**, the model for new songs.
   Nothing is downloaded until you press **Accept and download**. With **Not now** the app opens
   without a model; **Download** on the **Create** tab, or the next start, brings the license back.
2. The app downloads the publisher's files from [Hugging Face](https://huggingface.co), about 11 GB,
   and checks each one. If you quit, the download goes on where it stopped.
3. The app then makes the size you chose, on this computer. **Standard** (8-bit, the default) needs
   about half the memory of **Full** (16-bit), the published quality. The download is kept, so allow
   about 17 GB of free space for ACE Music V1 Flash at Standard.
4. The model is then used right away.

After that the app needs no internet connection.

![The first start](docs/screenshots/first-run-dark.png)

### Other models

Three more models are in **Settings** (the sliders button at the right) under **Model**:

| Model | What it adds | Download | Free space at Standard |
| --- | --- | --- | --- |
| ACE-Step 1.5 | Songs in 50 languages, covers, and redoing a part of a song | about 10 GB | about 15 GB |
| ACE-Step 1.5 XL | ACE-Step 1.5 with a music generator twice as large: slower, and needs more memory | about 25 GB | about 34 GB |
| ACE-Step 1.5 Base | Single tracks: take one out of a song, or add new ones | about 6 GB | about 10 GB |

Press **Download** at one: the app shows that model's own license first, and downloads nothing until
you accept it. Then press **Use** to change to it. A model you already have stays as it is.

## The window

| | |
| --- | --- |
| ![The Create tab](docs/screenshots/create-dark.png) | ![The Songs tab](docs/screenshots/songs-dark.png) |
| ![Settings](docs/screenshots/settings-dark.png) | ![The Songs tab in the light theme](docs/screenshots/songs-light.png) |

The tabs are **Create**, **Songs** and **API**. The sliders button at the right opens **Settings**;
press it again to go back. Options most people never change are under **Advanced**, closed until you
open it.

On a GPU, the orange line at the top also shows how much of its memory is free, for example
**GPU Free: 9.8 GB**. It counts every program that uses the card, and is read every 3 seconds while
the window is in front. On a Mac the GPU shares the computer's memory, so there it is what is left for
this app.

## Making a song

On the **Create** tab:

- **Start from**: **New song**, or, with one of the ACE-Step 1.5 models, another song on your
  computer (WAV, FLAC or MP3), which must be yours to use:
  - **Cover** keeps the song's tune and structure and plays it in the style you describe.
    **Closeness** sets how much it follows the song.
  - **Redo a part** makes the seconds you name anew and leaves the rest as it was. **Change** sets how
    far the part may go from what is around it. Give the lyrics of the whole song, with any new words
    in place. With **Plan first** on, the part gets new music; with it off, or with
    ACE-Step 1.5 Base, it keeps its old tune.
    A part that comes out louder than the song is turned down to match it.

  With ACE-Step 1.5 Base ([Other models](#other-models)) there are three more:
  - **Take out a track** gives one track of the song alone, such as the vocals or the drums. It is
    made anew from the song, so it is close to the original and not the same. It needs no style.
  - **Add a track** makes one new track that goes with the song, such as a bass. Describe only that
    track under **Style**. **Lyrics** count only for vocals and backing vocals.
  - **Complete a song** makes several tracks that a song of one or few tracks lacks, together.
    Describe them under **Style**.

  With **Mix in** on, the new tracks are put on top of the song; with it off, they come alone.
  Now and then the model gives back the song itself, or silence, or another instrument instead of
  the vocals. The app notices most of these and begins again, up to 4 tries in all, and writes it in
  the log. If the track isn't right, or singing is missing in a part of it, try another seed; a style
  that names the instrument helps.

  The result is as long as the song it starts from. ACE Music V1 Flash can only make new songs.
- **Style**: genre, mood, instruments and voice in a few words, for example `warm acoustic folk,
  female voice, fingerpicked guitar`.
- **Lyrics**: the words to sing. Put section names on lines of their own, such as `[verse]`,
  `[chorus]` or `[bridge]`.

**Song**

- **Instrumental** (off by default): no singing, whatever the lyrics hold.
- **Auto length** (on by default): the model chooses how long the song is. Turn it off for a slider
  from 10 seconds to 10 minutes.
- **Language**: the language that is sung, one of 50. With Auto the model goes by the lyrics.

**Output**

- **After making it**: Play, Save or Both (the default).

**Advanced**

- **Random seed** (on by default): every song is new. Turn it off and type a number to make the same
  song again from the same settings.
- **Auto tempo** (on by default): turn it off to set the beats per minute.
- **Auto beat** (on by default): turn it off to choose the beats of a bar: 2/4, 3/4, 4/4 or 6/8. Blues,
  rock and pop are mostly 4/4.
- **Auto steps** (on by default): the model's own number of steps. Turn it off to set it; more steps
  take longer.
- **Plan first** (on by default): the model writes a plan of the song before the music. That gives a
  better structure and takes longer. Not shown for ACE Music V1 Flash, which
  always plans, or for ACE-Step 1.5 Base, which has no planner.
- **Key**: Auto, or the key and scale you choose.

**Make song** starts, and becomes **Stop** while the song is being made. The bar shows how far it
has got. When it is done, **Play** and **Pause** and the slider play it in the app. While a song
is being made, nothing can be played.

## Your songs

The **Songs** tab lists what you saved, newest first. For each song: **Play**, **Show in folder**,
**Use again** (puts its style, lyrics and settings back on the Create tab) and **Delete**.

Songs are MP3 files (320 kbit/s), or WAV files (48 kHz, stereo, 24-bit, about 7 times larger), or both,
as you choose with **Song format** in **Settings > General**. A small `.json` file beside each holds how
it was made. Each song also carries its title, style, lyrics and settings (model, size, seed, and the tempo,
key, beat and length you set) inside its own file, where other players show them. No folder names
and nothing about you go in. A new song never replaces an older one.

If the app cannot write in the save folder, the song stays in the player: press **Choose folder…**
there to keep it in another one. On Windows this happens when **Controlled folder access** in Windows
Security protects the folder; you can also allow the app there. A Mac asks whether the app may
use the Downloads folder. If you said no, allow it in **System Settings**, **Privacy & Security**,
**Files and Folders**.

Songs go to an `aiMusicTools` folder in Downloads, unless you choose another folder in **Settings >
General**. Installations from before version 0.1.34 keep using the one in Music.

## Settings

- **General**: the theme (Auto follows the system, or Dark or Light), the text size, the save folder,
  and whether songs are saved as MP3 (the default), WAV or both.
- **Model**: download, use or delete a model, and choose Standard or Full. A download in progress can
  be canceled.
- **Engine**: **Device** is Auto (the graphics card when there is a usable one) or CPU. **Threads** is
  how many processor cores are used; all of them by default.
- **Advanced**: **Debug log** (off by default) writes down what the app does. With it off, only
  problems are written.
- **License**: when each model's license was accepted, and **Read it** to see the text again.
- **About**: version, build and commit; the credits of the models and of the software the app is built
  with; and **Read the full guide online**, which opens this guide in your web browser.

## Where things are kept

| | Mac | Windows | Linux |
| --- | --- | --- | --- |
| Settings (`settings.toml`) | `~/Library/Application Support/aiMusicTools` | `%APPDATA%\aiMusicTools\config` | `~/.config/aimusictools` |
| Models (`models`) and the log (`aimusictools.log`) | `~/Library/Application Support/aiMusicTools` | `%APPDATA%\aiMusicTools\data` | `~/.local/share/aimusictools` |
| Songs, unless you choose another folder | `~/Downloads/aiMusicTools` | `Downloads\aiMusicTools` | `~/Downloads/aiMusicTools` |

The log stays one file: its oldest lines go after 30 days, or when it passes 1 MB.

To remove everything, uninstall the app and delete these folders.

**A separate copy:** start the app with the environment variable `AIMUSICTOOLS_HOME` set to a folder,
and that copy keeps its settings, log and songs there. It uses the same models, unless
`AIMUSICTOOLS_MODELS` names another folder.

## Local API for other apps

Turn on **Local API** on the **API** tab to let other programs on this computer ask for songs. It is
off by default. It listens on `127.0.0.1` only, at port 8785 unless you choose another, so other
computers cannot reach it. Web pages cannot use it either: a request that comes from another site, or
names another host than `127.0.0.1` or `localhost`, is refused with 403. A song must be asked for with
the header `Content-Type: application/json`, else the answer is 415.

Ask for a song:

```
curl -s -X POST http://127.0.0.1:8785/v1/songs -H 'Content-Type: application/json' -d '{"style":"warm acoustic folk, female voice","lyrics":"[verse]\nMorning on the river"}'
```

The answer has the song's `id` and `state`. Ask how far it is, and fetch it when it is done:

```
curl -s http://127.0.0.1:8785/v1/songs/<id>
curl -s http://127.0.0.1:8785/v1/songs/<id>/audio -o song.mp3
```

| Call | What it does |
| --- | --- |
| `GET /v1/status` | The app's version, build and commit, the model in use, what it is doing and on which device |
| `GET /v1/models` | The models: `id`, `title`, `download_bytes`, `downloaded`, `in_use`, `license` |
| `POST /v1/songs` | Starts a song; answers 202 with `id` and `state` |
| `GET /v1/songs/<id>` | `state` (`waiting`, `running`, `done`, `failed` or `stopped`), `stage`, `progress` from 0 to 1, `seconds`, `seed`, `format` (`wav` or `mp3`, once saved), `error` |
| `GET /v1/songs/<id>/audio` | The song as it was saved, a WAV or an MP3; 409 until it is done |
| `POST /v1/songs/<id>/cancel` | Stops it |

What `POST /v1/songs` takes, as JSON. All of it is optional, but `style` or `lyrics` must hold text:

| Field | Meaning |
| --- | --- |
| `style` | The style in words |
| `lyrics` | The lyrics, with section names such as `[verse]` on their own lines |
| `instrumental` | `true` for no singing |
| `seconds` | The length, 10 to 600; a number outside that counts as the nearest one inside. The model chooses when left out |
| `language` | The language sung, as a code such as `en` |
| `bpm` | The tempo |
| `key` | The key and scale, such as `C major` |
| `beat` | The beats of a bar: `2/4`, `3/4`, `4/4` or `6/8` |
| `seed` | A number that makes the same song again |
| `steps` | How many steps the music generator takes, 1 to 200 |
| `plan_first` | Whether the model plans the song first. ACE Music V1 Flash always does, ACE-Step 1.5 Base and covers never |
| `cover` | Makes a cover: `{"file_name": "song.mp3", "data_base64": "...", "closeness": 1.0}`; `closeness` is 0 to 1 and may be left out |
| `redo` | Makes a part anew: `{"file_name": "song.mp3", "data_base64": "...", "from": 12, "to": 20, "change": 0.5}`, in seconds; `change` is 0 to 1 and may be left out |
| `extract` | Takes one track out: `{"file_name": "song.mp3", "data_base64": "...", "track": "vocals"}`; needs no `style` or `lyrics` |
| `add` | Makes one new track: `{"file_name": "song.mp3", "data_base64": "...", "track": "bass", "mix": true}`; with `mix` false it comes alone, without the song; `true` when left out |
| `complete` | Makes several new tracks: `{"file_name": "song.mp3", "data_base64": "...", "tracks": ["drums", "bass"], "mix": true}`; without `tracks` the model chooses |

`data_base64` is the song itself, a WAV, FLAC or MP3, as base64; `file_name` tells which by its
ending. The app deletes its copy when the order is done, stopped or failed. A request can be up to
512 MB, its texts together 100,000 characters. An order can hold only one of these. `cover` and
`redo` need one of the ACE-Step 1.5 models; `extract`, `add` and `complete` need ACE-Step 1.5
Base. The tracks are `vocals`, `backing_vocals`, `drums`, `percussion`,
`bass`, `guitar`, `keyboard`, `strings`, `brass`, `woodwinds`, `synth` and `fx`.

Songs made this way are always saved in the save folder. An error answers with
`{"error": "..."}`: 503 means no model is ready, 413 that the request is too large. 429 means busy:
4 requests are being answered, or 2 orders that came with a song are not done yet.

## Model licenses

aiMusicTools does not include any model. Each one is a separate download from its publisher, made
only when you choose it and accept its license, and each comes under its own license, not the app's.
Its terms are between you and the model's publisher; a model you never download never applies to you.

| Model | Used for | License | Commercial use |
| --- | --- | --- | --- |
| ACE Music V1 Flash (ACE Music) | Songs | ACE Music v1 Flash Community | Yes, up to $500,000 of yearly revenue, with credit and use rules |
| ACE-Step 1.5 (ACE Studio and StepFun) | Songs | MIT | Yes |
| ACE-Step 1.5 XL (ACE Studio and StepFun) | Songs | MIT | Yes |
| ACE-Step 1.5 Base (ACE Studio and StepFun) | Single tracks of songs, and songs | MIT | Yes |
| Qwen3-Embedding-0.6B (Qwen team), part of every ACE-Step 1.5 model | Reading the style and lyrics | Apache 2.0 | Yes |

- **ACE-Step 1.5:** the music generator, the planner and the sound decoder, under the MIT license.
  Copyright (c) 2026 ACEStep. The files come from
  [ACE-Music/Ace-Step1.5](https://huggingface.co/ACE-Music/Ace-Step1.5) (revision
  19671f406d603126926c1b7e2adc169acbcade22). The planner was trained from
  [Qwen3-1.7B](https://huggingface.co/Qwen/Qwen3-1.7B) by the Qwen team, Copyright 2024 Alibaba Cloud
  ([Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)). The app makes the 8-bit size
  from these files on your computer. The publisher asks you to check that your songs are original and
  to say that AI was used. The app shows the license for you to accept before the first download.
- **ACE-Step 1.5 XL:** its music generator, under the MIT license. Copyright (c) 2026 ACEStep. The
  files come from [ACE-Music/acestep-v15-xl-turbo](https://huggingface.co/ACE-Music/acestep-v15-xl-turbo)
  (revision d4a0b288b83ebb7e25a8c0b32c573c22e134e8ee), and its planner, sound decoder and text
  encoder from the ACE-Step 1.5 repository above. The app makes the 8-bit size from these files on
  your computer and shows the license for you to accept before the first download.
- **ACE-Step 1.5 Base:** its music generator, under the MIT license. Copyright (c) 2026 ACEStep. The
  files come from [ACE-Music/acestep-v15-base](https://huggingface.co/ACE-Music/acestep-v15-base)
  (revision e432212fec32b8965a14ffa57ae653438d6abd14), and its sound decoder and text encoder from
  the ACE-Step 1.5 repository above. It has no planner. The app makes the 8-bit size from these files
  on your computer and shows the license for you to accept before the first download.
- **Qwen3-Embedding-0.6B:** the text encoder of the ACE-Step 1.5 models, by the
  [Qwen team](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B), under the
  [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). It comes with the download
  of each of them.
- **ACE Music V1 Flash:** licensed under the
  [ACE Music v1 Flash Community License Agreement](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash/blob/24af681c6be59f85cca8213a898de2e0b854ea04/LICENSE).
  © 2026 TimeDomain, Inc. All Rights Reserved. The files come from
  [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) (revision
  24af681c6be59f85cca8213a898de2e0b854ea04), and the app prepares them for use on your computer. The
  app shows the license for you to accept before the first download. Commercial use needs a separate
  written license from the publisher once your yearly revenue, with your affiliates, passes $500,000;
  offering the model to others as a music generation service always needs one. The model and its songs may not be used to train other AI models. Its use
  policy also rules out, among others, imitating a real singer without consent, unlawful use, harming
  minors, harassment and deceiving people in elections. Its language model is derived from
  [Qwen3.5-2B-Base](https://huggingface.co/Qwen/Qwen3.5-2B-Base) by the Qwen team, Copyright 2026
  Alibaba Cloud ([Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)). The credit its
  license asks for: [ACE Music](https://acemusic.ai).

## License

aiMusicTools is licensed under MIT + Commons Clause (see [`LICENSE`](LICENSE)), with Take Two
Partners, LLC as licensor and copyright holder. The models come under their own licenses; see
[Model licenses](#model-licenses).

[PRIVACY.md](PRIVACY.md) says what the app stores and when it uses the internet, and
[CODE-SIGNING-POLICY.md](CODE-SIGNING-POLICY.md) says how the files are made and how to check a
download.

The app's license and the notices of everything built into it come with every copy: in
`aiMusicTools.app/Contents/Resources` on a Mac, in the folder it is installed in on Windows, and in
`/usr/share/doc/<package>` on Linux. [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) lists them all.

[PRIVACY.md](PRIVACY.md) says what the app stores and when it uses the internet, and
[CODE-SIGNING-POLICY.md](CODE-SIGNING-POLICY.md) says how the files are made and how to check a
download.

## Credits

- **Music models:** [ACE-Step 1.5](https://huggingface.co/ACE-Music/Ace-Step1.5),
  [ACE-Step 1.5 XL](https://huggingface.co/ACE-Music/acestep-v15-xl-turbo) and
  [ACE-Step 1.5 Base](https://huggingface.co/ACE-Music/acestep-v15-base) by ACE Studio and StepFun,
  MIT license, with the text encoder
  [Qwen3-Embedding-0.6B](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B) by the Qwen team, Apache
  License 2.0 (see [Model licenses](#model-licenses)). The weights are not part of the app: you
  download them after accepting the license. The engine is our own, written for aiMusicTools in Rust
  on ggml.
- **Music model:** [ACE Music V1 Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) by
  [ACE Music](https://acemusic.ai), community license (see [Model licenses](#model-licenses)). Its
  weights are not part of the app either, and the engine is our own.
- **Reading MP3 and FLAC:** [Symphonia](https://github.com/pdeljanov/Symphonia) (MPL 2.0, used
  unchanged) and [claxon](https://github.com/ruuda/claxon) (Apache License 2.0).
- **Tensor library:** [ggml](https://github.com/ggml-org/ggml) (MIT).
- **Vulkan shaders (Windows and Linux):** made by ggml with
  [Shaderc](https://github.com/google/shaderc) by Google (Apache License 2.0),
  [glslang](https://github.com/KhronosGroup/glslang) (BSD and others),
  [SPIRV-Tools](https://github.com/KhronosGroup/SPIRV-Tools) (Apache License 2.0),
  [SPIRV-Headers](https://github.com/KhronosGroup/SPIRV-Headers) (MIT) and
  [Vulkan-Headers](https://github.com/KhronosGroup/Vulkan-Headers) (Apache License 2.0 or MIT) by The
  Khronos Group.
- **Window:** [egui](https://github.com/emilk/egui) (MIT or Apache License 2.0), with the fonts Ubuntu
  Light by Canonical (Ubuntu Font Licence 1.0), Hack by Source Foundry (MIT and Bitstream Vera), Noto
  Emoji by Google (SIL Open Font License 1.1) and emoji-icon-font by John Slegers (MIT).
- **Local API:** [tiny_http](https://github.com/tiny-http/tiny-http) (MIT or Apache License 2.0),
  included with aiMusicTools' own changes, which limit
  how much of a request is read and keep the server running after a failed connection.
- **Downloads:** encrypted connections by [ring](https://github.com/briansmith/ring) (Apache License
  2.0 and ISC).
- **Folders:** [option-ext](https://github.com/soc/option-ext) (MPL-2.0), unchanged; its source is at
  that link.
- **Windows setup:** made with the [WiX Toolset](https://github.com/wixtoolset/wix) (MS-RL). It also
  installs Microsoft's C++ runtime files, unchanged, under the
  [Visual Studio license terms](https://visualstudio.microsoft.com/license-terms/).
- **CUDA files:** NVIDIA's CUDA Runtime and cuBLAS, unchanged, under the
  [CUDA Toolkit End User License Agreement](https://docs.nvidia.com/cuda/eula/). Only in the files
  named `cuda`.
