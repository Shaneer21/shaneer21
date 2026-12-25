# Video Subtitles

## Settle the deliverable and style first

- Establish the subtitle language, whether the user wants subtitles burned into the video, a separate SRT file, or both. Deliver both when the destination is unstated, since the SRT stays reusable for uploads and later style changes.

- Check memory and the conversation for a subtitle style the user has already settled, such as size, position or background, and apply it without asking again.

- Probe the video with `ffprobe` before choosing any style values, and keep the original resolution and aspect ratio unless the user asks for a different size. Subtitle font size and margins only mean something relative to the actual frame.

## Build timed cues from the speech

- Transcribe with segment timestamps, following the `transcribe_recordings` skill for the transcription itself, and keep those timings attached to the text through translation.

- Treat garbled output, repeated-token loops or long stretches with no clear words as a failed transcription of that stretch, not as material to polish. Retry that stretch with the correct spoken language set, shorter chunks or a check against the audio before writing cues from it.

- Write each cue from what was actually said in its segment, and keep a note of any cue you could not make out or translated only approximately instead of inventing fluent dialogue for it.

- Keep cues to one or two short lines that can be read in the time they are on screen, splitting a long sentence across cues at natural pauses rather than shrinking the text to fit it.

## Check the style on sample frames before rendering

- Start from a restrained style unless the user asks for more: small text relative to the frame width, bottom-centre alignment, and a thin outline or shadow for legibility instead of an opaque background box. In ASS `force_style` terms that is `BorderStyle=1` with `Alignment=2`, where `BorderStyle=3` draws the background box.

- Render a short sample or extract still frames at a few cue times, including a bright scene and a dark scene, and inspect them with `muse.read` before rendering the whole video. Check the text size against the frame, the distance from the bottom edge, whether a background box is showing, contrast, line breaks, and whether the text covers faces or the action that matters.

- Fix the style values from what the sample frames show rather than reusing numbers from a video of a different size, and show the sample for approval when the user has been directing by correction or the style is a close call. A full render is slow, so a style mistake found on a sample costs seconds instead of another full render.

## Render, verify and deliver

- Burn the subtitles in with the checked style, keeping the original audio, then verify the output duration and extract frames from the start, middle and end to confirm the cues appear where intended before presenting the video as ready.

- Deliver the settled files together, passing on the note about any approximate or uncertain cues.

- When the user corrects only the style, reuse the existing SRT and change only the style values, then re-check sample frames. Do not re-transcribe or re-translate for a styling change.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Embed a selectable subtitle track instead of burning text in when the playback platform supports it, so the user can turn subtitles off or restyle them without a new render.

- Offer the SRT alone for platforms such as YouTube that accept an uploaded subtitle file, when the user does not need the text fixed into the picture.
