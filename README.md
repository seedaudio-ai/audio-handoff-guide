# Audio handoff checklist for short videos

A project can play in sync in one editor and still arrive out of sync when someone imports the voice, effects, and ambience into another. This guide from the [Seed Audio](https://seedaudio-ai.com/) team shows how to deliver separate tracks that all line up with one reference video. It applies to recorded, generated, and dubbed audio.

## What to put in the handoff

| File | What it is for |
| --- | --- |
| `reference.mp4` | Locked picture with a temporary mix so the receiving editor can check intent and timing |
| `dialogue.wav` | Speech only, aligned to the beginning of the reference video |
| `effects.wav` | Spot effects and Foley at their intended frame positions |
| `ambience.wav` | Background bed with its transitions intact |
| `handoff.md` | Time origin, tracked changes, known limitations, and two sync markers |

Use the format and channel layout agreed with the receiving editor. PCM WAV at 48 kHz is a common option for video. Deliver all of the timing-critical stems from the same time origin, even when one starts with several seconds of silence. Put delivery version identifiers in the folder name or manifest so a reviewer can keep the reference and stems together.

## Keep the same origin

Imagine a 12-second product demonstration. The narration first speaks at 0:01.800, a switch clicks at 0:04.400, and the backing ambience starts at 0:00.000. If the effects export starts at its first non-silent sample, importing it at the frame-zero origin puts the switch click at the beginning of the montage. A full-length export keeps the silence before the click so that it still lands at 4.400 s.

If you receive an intentionally trimmed effect, note the intended placement rather than measuring only the clip length. This example makes a stereo, 48 kHz handoff WAV from a clip containing a single effect. It puts the clip's first sample at 4.400 s and writes exactly twelve seconds. The effect file must be trimmed to the desired start sample before running this example.

```bash
ffmpeg -hide_banner -i switch-click.wav \
  -af "adelay=4400:all=1,apad,atrim=duration=12" \
  -ar 48000 -ac 2 -c:a pcm_s24le effects.wav
```

For clips with natural lead-in, use the documented placement offset and leave the lead-in in the source. For independently recorded material, verify sync first and export from the editor's timeline if possible. Re-encoding alone cannot align a track that began at an unknown time.

## Inspect the finished files

Probe the exports that will actually be delivered. `ffprobe` lists metadata, including any stream start time carried by a container. Many WAV files have no stream start time, so their alignment comes from the agreement that sample zero maps to the beginning of the reference export.

```bash
for file in reference.mp4 dialogue.wav effects.wav ambience.wav; do
  printf '\n%s\n' "$file"
  ffprobe -v error \
    -show_entries stream=index,codec_type,codec_name,sample_rate,channels,start_time,duration \
    -of compact=p=0:nk=0 "$file"
done
```

Matching durations and sample rates are useful packaging checks. Follow them with playback checks at two separate events, such as the switch click near the beginning and the last spoken instruction near the end. When a late marker is wrong but the earlier one is right, inspect the edit around the late marker and the duration between the two. An arbitrary track shift moves both.

## Review the import the way a recipient will

1. Create a fresh project and import the reference and each stem.
2. Align the reference and the WAVs to the origin declared in the handoff. Avoid auto-trimming silence on import.
3. Play both sync markers with the reference mix muted and the delivery stems enabled.
4. Listen across cuts for ambience gaps, doubled sound, or abruptly truncated reverb tails.
5. Compare the reconstructed mix with the guide mix at a matched listening level. Check whether the voice stays intelligible without unexpectedly loud effects.
6. Document deviations. If a stem intentionally overlaps a cut or fades early, say which shot and which version it affects.

A guide mix is a check on intent and timing. A reconstruction may differ in loudness or tone if the guide used mix-bus processing. Keep the guide and the delivered stems available so the recipient can compare both without assuming that every waveform must match sample-for-sample.

## A sample handoff note

```text
Picture: kitchen-demo-v04/reference.mp4
Origin: first exported picture frame (00:00.000)
Duration: 12.000 s
Audio convention: stems start at the picture origin
Marker 1: switch click at 00:04.400 (effects.wav)
Marker 2: final instruction begins at 00:09.720 (dialogue.wav)
Review: verify that the room bed continues through the cut at 00:07.200
Known difference: the guide mix includes a compressor on the mix bus
```

For multilingual work, keep separate voice tracks for each language against the same locked picture. Recheck the last instruction in each language after edits to speech timing. A slightly longer sentence can survive an early spot check and still overlap the final cut.

Seed Audio runs in a browser and supports generating dialogue, adding sound to video, dubbing, and separating audio stems. Seed Audio 1.5 supports up to six reference voices and up to six minutes per generation. Use reference recordings with the voice owner's explicit permission. Generation requires an account, and eligible accounts can access a limited trial. This checklist also works with recorded assets and ordinary editing tools.
