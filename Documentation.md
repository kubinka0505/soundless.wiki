This page displays the documentation of the `Config.json`'s parameters for the latest version of the program.

### Emoji Indicators
⚠️ - Possibly unexpected events.<br>
ℹ️ - Tips about program usage.

---

# Preferences
`Format`
<br>&emsp;&emsp;Optimize files in this format only. **Default is `WAV`**.
- ⚠️ **Changing format to other than `AIFF`, `FLAC`, `MP3`, `OGG` or `WV` can make the program broken! Use with caution!**

<br>

`Detect_Mono`
<br>&emsp;&emsp;Converts audio file to mono format if its channels' [MD5 sums](https://wikipedia.org/wiki/MD5) are identical. **Default is `true`**.

---

## Modify
### Normalize
`Enabled`
<br>&emsp;&emsp;Enables audio normalization. **Default is `true`**.

<br>

`Headroom`
<br>&emsp;&emsp;Performs normalization to `0.00 dBFS - Value`. **Default is `0.01`**.

<br>

### Remove_DC_Offset
`Enabled`
<br>&emsp;&emsp;Enables [FFmpeg *high-pass* filter](https://ffmpeg.org/ffmpeg-filters.html#highpass). **Default is `false`**.

<br>

`Frequency`
<br>&emsp;&emsp;Filter frequency. **Default is `5.0`**.

---

## Initial Directory
`Location`
<br>&emsp;&emsp;Initial directory in selection prompt. **Default is `~/Downloads`**.

<br>

`Select_Latest`
<br>&emsp;&emsp;Selects the newest directory found in the initial one. **Default is `false`**.

---

# Packages
ℹ️ **Packages are detected automatically on [Ubuntu](https://wikipedia.org/wiki/Ubuntu)** (built-in `apt` module)

<br>

`FFmpeg`
<br>&emsp;&emsp;Location of [`FFmpeg`](https://ffmpeg.org).

<br>

`Sox`
<br>&emsp;&emsp;Location of [`SoX`](http://sox.sourceforge.net).

---

# Settings
## Messages
`Batch_Processing_Warning`
<br>&emsp;&emsp;Shows batch processing warning popup. **Default is `true`**.

<br>

`Open_Target_Directory`
<br>&emsp;&emsp;Shows directory opening confirmation popup. **Default is `true`**.

---

`Colored_Prints`
<br>&emsp;&emsp;Enables colored terminal output. **Default is `true`**.