# Privacy

aiMusicTools runs on your own computer. It has no account, no server of its own, no analytics and no crash reporting. **Your lyrics, styles, songs and sound files are never sent to the author or to anyone else.**

## When it uses the internet

- **Model downloads.** The app comes without a model. When you choose one and accept its license, the app downloads the publisher's files from [Hugging Face](https://huggingface.co) (`https://huggingface.co` and the download servers it points to). As with any download, Hugging Face sees your IP address, the files asked for and the name of the app. No sign-in or access token is sent. See the [Hugging Face privacy policy](https://huggingface.co/privacy).
- **Links.** Links in the window, such as the online guide on GitHub, open in your own web browser, and only when you click them.

Nothing else. After a model is downloaded, making songs needs no internet connection. The app does not check for updates.

## The local API

The local API lets other programs on the same computer ask for songs. It is off until you turn it on, and listens on `127.0.0.1` only, so other computers cannot reach it. Requests from web pages are refused. It has no password: while it is on, any program on your computer can use it. A song sent with a request is kept in the app's data folder until the order is done, stopped or failed, and then deleted.

On Windows the app also listens on a port of `127.0.0.1` while it runs, only so that starting it a second time brings the open window to the front.

## What it stores on your computer

| What | Mac | Windows | Linux |
| --- | --- | --- | --- |
| Settings, with the date you accepted each model's license | `~/Library/Application Support/aiMusicTools` | `%APPDATA%\aiMusicTools\config` | `~/.config/aimusictools` |
| Models and the log | `~/Library/Application Support/aiMusicTools` | `%APPDATA%\aiMusicTools\data` | `~/.local/share/aimusictools` |
| Songs, unless you choose another folder | `~/Downloads/aiMusicTools` | `Downloads\aiMusicTools` | `~/Downloads/aiMusicTools` |

- Beside each saved song is a small `.json` file that holds how it was made: the style, the lyrics and the settings.
- The song's own file holds its title, style, lyrics and settings too, so whoever you give a song to can read them. No folder names, dates or anything about you or your computer are in it.
- The log holds problems and a few milestones. With **Debug log** on (it is off by default) it also holds what the app did and how long it took. Lines are removed after 30 days, or sooner when the file passes 1 MB. The log stays on your computer.

To remove everything, uninstall the app and delete these folders.

## The models

Each model comes from its own publisher under its own license; see [Model licenses](README.md#model-licenses). The models run on your computer and send nothing to their publishers.

## Contact

Questions or problems: https://github.com/ai4coo/aiMusicTools/issues
