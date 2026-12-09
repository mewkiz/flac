## Git Submodule

To fetch the FLAC test files of the `testdata/flac-test-files` directory, run the following command:

```bash
git submodule update --init --recursive
```

## Public domain

The following testcase sounds have been released into the [public domain].

* [19875.flac](http://freesound.org/people/yawfle/sounds/19875/)
* [44127.flac](http://freesound.org/people/dland/sounds/44127/)
* [59996.flac](http://freesound.org/people/qubodup/sounds/59996/)
* [80574.flac](http://freesound.org/people/EsbenSloth/sounds/80574/)
* [172960.flac](http://freesound.org/people/qubodup/sounds/172960/)
* [189983.flac](http://freesound.org/people/raygrote/sounds/189983/)
* [191885.flac](http://freesound.org/people/Hedmarking/sounds/191885/)
* [212768.flac](http://freesound.org/people/qubodup/sounds/212768/)
* [220014.flac](http://freesound.org/people/djani00/sounds/220014/)
* [243749.flac](http://freesound.org/people/unfa/sounds/243749/)
* [256529.flac](http://freesound.org/people/tymorafarr/sounds/256529/)
* [257344.flac](http://freesound.org/people/arseniiv/sounds/257344/)

*Note:* run `convert_to_verbatim.sh` to convert the above FLAC test files to verbatim encoding (used by the prediction analysis test case).

The following testcases were generated synthetically and are released into the [public domain]:

* sine-176400.flac - 1 second, 176.4 kHz, 24-bit stereo sine (440 Hz left, 660 Hz right).
* sine-24000.flac - 1 second, 24 kHz, 16-bit mono 440 Hz sine.

Generated with FFmpeg n9.1 and flac 1.5.0:

```bash
ffmpeg -f lavfi -i "sine=frequency=440:sample_rate=176400:duration=1" -f lavfi -i "sine=frequency=660:sample_rate=176400:duration=1" -filter_complex amerge=inputs=2 -c:a pcm_s24le sine-176400.wav
flac -8 -o sine-176400.flac sine-176400.wav

ffmpeg -f lavfi -i "sine=frequency=440:sample_rate=24000:duration=1" -c:a pcm_s16le sine-24000.wav
flac -8 -o sine-24000.flac sine-24000.wav
```

[public domain]: https://creativecommons.org/publicdomain/zero/1.0/

The following flac files are CC BY 4.0:

* [8297-275156-0011.flac](http://www.openslr.org/12/) - a single file from the LibriSpeech ASR corpus, by Vassil Panyotov and DanielPovey.
