# Format

Subtitles are in [SRT](https://en.wikipedia.org/wiki/SubRip) format.

# Process

After recording a Codio, extract the `audio.mp3` file and use a service to process the audio into an SRT format file called `subtitles.srt`. Insert that file into the Codio file at its root level.

Currently, [IBM's Watson Speech-To-Text](https://cloud.ibm.com/docs/speech-to-text) [API service](https://cloud.ibm.com/apidocs/speech-to-text) is being used and then converted into SRT format with some custom scripts.

# Usage

```shell
./curl_watson.sh <audio_file> [output_file.stt]
```

```shell
./convert.js <stt_file> [extension] > <output_file.extension>
```

`convert.js` wraps [Watson_Closed_Captioning](https://github.com/DThompson55/Watson_Closed_Captioning).
