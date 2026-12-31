# FrameSound v0.1.0

**Read-only technical audio QC for a single local audio or video file.** FrameSound is a standalone functional CLI for the planned PreserveFrame ecosystem. It measures each audio stream separately using FFmpeg/ffprobe and decoded float samples. It does not normalize, remix, replace, repair, isolate, resample the original, write a new audio file, generate music, determine artistic quality, or access the cloud.

## Quick start

Install Python 3.10+ and FFmpeg (including **ffprobe**) on your system; both executables must be on PATH. A build with the `ebur128` and `silencedetect` filters and PCM float encoder is required. No Python third-party dependencies. Extract the source archive, open a terminal there:

```sh
python -m framesound --version
python -m framesound analyze "/local/path/to/clip.mov"
python -m framesound analyze "/local/path/to/clip.mov" --json "/local/path/qc.json" --csv "/local/path/qc.csv"
```

Windows:

```powershell
py -3 -m framesound analyze "D:\Footage\C0001.MP4" --json "D:\QC\C0001_audio.json" --csv "D:\QC\C0001_audio.csv"
```

Create report directories first. The source must be one existing regular local media file (no symlink/reparse-point paths). No automatic scan, URL, playlist, concat manifest or network access. Only an explicit list of ordinary media demuxers and local file/pipe protocols are allowed. Unlisted containers are declined, not guessed. Reports are optional and exclusively created; existing files (including the source) are never overwritten. If a later report write fails, an earlier report may remain. The reports contain the private source path and derived metadata, so share them consciously.

### Custom thresholds

```sh
python -m framesound analyze clip.wav --clip-threshold 0.999 --silence-db -55 --min-silence 0.75
```

- `--clip-threshold` absolute linear sample amplitude in (0,1]; default 32767/32768 ≈ 0.9999695 (PCM16 positive rail). A decoded finite sample whose absolute value is at or above this threshold counts as a **near-full-scale candidate**, not proof of clipping. Decoded float samples whose absolute amplitude is greater than 1.0 are separately counted as **over-full-scale**. Count is across scalar samples, not distinct timeframes; each channel has its own candidate/overs counts.
- `--silence-db` default -60 dBFS, within -120…0 dBFS.
- `--min-silence` default 0.5 seconds; 0.001 through 86400 seconds. FFmpeg `silencedetect` detects periods when all channels remain below the selected threshold for the minimum duration, and reports intervals. These may be intentional silence, not automatically an error.

Exit 0 means all audio streams were decoded and the requested measurement process completed; this is **not an audio-quality pass**. Quiet/short streams for which loudness cannot mathematically be established have explicit unknown statuses rather than invented numbers. Exit 2 means partial/failed stream measurements (see report), exit 1 invalid inputs/dependencies/no audio/output collision/unsafe or changed source, exit 130 interrupted.

## Report fields

- Audio-stream count and stream index, codec, source sample format/bit-depth metadata (null if unknown), stream/format duration metadata, sample rate, channel count and channel layout (not inferred if absent).
- Decoded interleaved sample frame count, scalar sample count, duration computed from decoded frames / declared sample rate; a **sample frame** includes one sample for every channel.
- Integrated EBU R128 LUFS from FFmpeg. A short (<400 ms) stream, no gated blocks, missing/nonfinite or multiple summary logs, or nonfinite samples produce an appropriate status and null rather than reporting impossible loudness. Raw FFmpeg log value is included separately where available.
- Estimated true peak (dBTP) from FFmpeg's EBU R128 true-peak mode. FFmpeg prints the result as dBFS under the "True peak" summary; FrameSound labels the measured true peak dBTP and preserves the raw log value. Nonfinite/no-report values are null. FFmpeg rounds logged measurements, commonly to 0.1 dB/LU.
- Decoded sample peak (linear and dBFS), near-full-scale candidates, decoded float overs, nonfinite samples and per-channel peak/counts. Negative or positive rail values can occur without audible clipping; even many candidates do not prove clipping. Conversely clipped audio can be attenuated later and evade this check. This is not a distortion detector.
- Silence intervals and measurement status. Timestamps are reconstructed in decoded **stream-relative sample time**, starting at zero, not original container PTS/video timeline. Timestamp gaps/discontinuities are not filled in.
- Stereo L/R Pearson sample correlation (-1…+1), DC-centered and computed while decoding. For stereo, +1 means strongly correlated, -1 opposing, 0 decorrelated; a highly negative value may warn about mono fold-down cancellation. Mono, multichannel, constant or nonfinite streams have unknown/not-applicable status, not an invented zero. This is not a complete phase/fold-down or spatial quality assessment.
- JSON has all report fields. CSV has one row per stream with source path, thresholds, core metrics and structured details. Text/array cells use JSON encoding (parse with `json.loads`) to preserve punctuation and prevent CSV spreadsheet formula injection.

Source identity, size and modification timestamp are checked before/after probing and each stream analysis. Media content and metadata are not modified; OS access timestamps may naturally change on read.

## Limitations

Initial v0.1.0 is a CLI source release, not a calibrated delivery certification or GUI. FFmpeg's EBU R128 results depend on codec, channel layout, duration, decoding and installed FFmpeg version. The engine decodes to interleaved float32 at FFprobe's reported stream sample rate and channel count; inputs changing layout/rate midstream are not certified (multiple filter summaries are flagged). Lossy audio may yield decoded overs; results describe the decoded stream, not source editorial intent. Loudness and clipping QC does not judge dialog audibility, EQ, hiss, clicks, creative dynamics, source sync or whether a release meets a particular broadcast/platform standard. Silence logs with missing/malformed intervals are flagged partial rather than invented. Unknown metadata remains null. For reliable results use stable local media and compare against a calibrated meter/player as necessary.

Windows/Linux automated CI is configured for Python 3.10 and 3.12 and FFmpeg install. Local verification was Python 3.12/Linux with FFmpeg 7.1.6; no claim of hosted CI passing, Windows/Mac hardware testing or physical media testing.

## Test

```sh
python -m unittest discover -s tests -v
```

Tests create short, synthetic **technical test signals** (sine, silence, PCM16 rails, float overs and controlled stereo pairs), synthetic containers with audio/video and multiple audio streams. No private music, recording, or source footage bundled. They verify measured LUFS/true peak against numerical bounds, exact decoded sample counts, silence intervals, channel correlation, no-audio/malformed/playlist refusal, report no-overwrite, source bytes unchanged, and actual CLI output.

## Rights

Public availability alone does not grant an open-source license. No user assets or third-party software are bundled. License selection and distribution terms remain with the project owner.
