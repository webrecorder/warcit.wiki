With the 0.4.0, warcit introduces a new workflow for converting video/audio files into web-friendly formats
and then placing them into WARCs along with transclusion metadata to enable access from within a containing page.
To allow for maximum flexibility, this process is split into two phases: conversion and transclusion WARC creation.

## 1) Media Conversion

warcit now includes a standalone conversion utility, `warcit-converter` which can be used to batch convert files in a directory structure based on extension/regex matching.

The [default rule set](https://github.com/webrecorder/warcit/blob/video-conversion/warcit/default-conversion-rules.yaml) specifies conversions .flv and other video + audio formats into several standard formats using [ffmpeg](https://www.ffmpeg.org/). The conversion process can be run separately from WARC creation and outputs
converted files into a separate directory, recreating the same directory structure.

For example, given a directory structure:

```
- data/
    - videos/
         - video_file.flv
         - an_audio_rec.ra
```

Running `warcit-converter http://www.example.com/ ./data/` with the default rules will result in converted files written into `./conversions` directory (by default).

The full url of each file, as with warcit, is created by adding the prefix to the path.
The input media in this example would have a full url of `http://example.com/media/video_file.flv` and
`http://example.com/media/an_audio_file.ra`. The converted files simply have additional extensions added
for the full url, eg: `http://example.com/media/video_file.flv.mp4`, `http://example.com/media/an_audio_file.ra.web`, etc...

```
- data/
    - media/
         - video_file.flv
         - an_audio_rec.ra
- conversions/
    - warcit-conversion-results.yaml
    - media/
         - video_file.mp4
         - video_file.webm
         - video_file.mkv
         - an_audio_rec.mp3
         - an_audio_rec.ogg
         - an_audio_rec.opus
 
```

The results of each conversions are written into `warcit-conversion-results.yaml`. This file can
then be used to analyze the results of the conversion, and to inform the transclusion metadata workflow.

## 2) Transclusion Metadata + WARC Creation

