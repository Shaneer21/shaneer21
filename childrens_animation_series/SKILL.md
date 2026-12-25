# Children's Animation Series

## Lock the characters first

- Build a character sheet before any episode video, and get the user's approval on each character's shape, colours, hair, accessories and size relative to the others.

- Apply one design correction at a time and restate every already approved trait in the next prompt, so a fix for one character does not drift the others.

- Write the anatomy out in full in every image and video prompt, including the exact limb count. For a four-legged animal, state four legs only, two front and two back, with no arms, hands or extra limbs, and movement like that animal rather than a person.

- Keep a short locked trait list per character beside the episode files, and copy it into every image and scene prompt, even when a reference image is attached, instead of relying on the model remembering an earlier image.

## Carry the cast into new formats

- Check memory and the approved character sheet for any character the user requires in every video before proposing a story, even when the user sends a reference video with a different cast or format.

- Adapt the reference video's pacing, narration, emotion and visual storytelling, not its cast, story or lines. Recast its roles with the established characters unless the user explicitly asks for new or human characters.

- Put every required character in the first story proposal itself. Do not present the established cast as an optional alternative to a story that leaves one of them out.

- For a short narrator-led reel, build one clear want, one visible kind or difficult choice, and one happy payoff, with the lesson stated plainly in the final line. Make each scene understandable from the picture before the narration explains it.

- For versions in two languages, lock one storyboard, visual sequence and timing first, then write each narration or dialogue version to fit those scenes in its own natural wording. Verify voices, speaker movement and subtitles separately for each language, and regenerate visuals for a language only when on-screen speech needs its own mouth movement.

## Write a shot list before generating

- Settle the exact age band for the episode before writing, since pace, vocabulary and humour differ across early childhood.

- Give each character a distinct young childlike voice description and keep that same description for every line and episode, unless the user asks to recast.

- Break the script into shots with one speaker per shot wherever possible. For each shot, name the speaker, the exact line, the voice, whose mouth moves, and the facial expression and body language that belong to that speaker.

- State in each shot prompt that every non-speaking character keeps their mouth closed and listens, so the wrong character does not appear to deliver the line.

- Split a two-speaker exchange into separate shots or cuts rather than asking one generated clip to switch speakers, voices and mouth movement at once.

## Test one scene, then generate the rest

- Generate one short dialogue scene first when a series is new, a character design has changed, or the user has corrected anatomy, voice or speaker movement.

- Inspect that test scene before generating the remaining scenes. Check limb count in motion, approved traits, which mouth moves, whether the voice matches the speaking character, and whether the voice sounds the right age.

- Show the test scene for approval when the user has been directing by correction, and only batch the remaining scenes after it passes.

- Check the assembled episode scene by scene against the same list before presenting it as ready or fixed. Do not claim a correction worked without looking at the new video.

- Change only the element the user asked to change in a revision, and name what stays unchanged when you present it.

## Put writing on the right surface

- Confirm which surface the user means before starting rework when they ask for writing children can read. The choices are the thumbnail, an opening title, subtitles, and the upload title or description, and a request that names none of them is ambiguous even when it names the language for each version.

- Include every plausible surface in any tappable choices, plus a way to say something else. Do not offer only subtitles and an opening title and then treat a tap on both as settling the surface, since the tap can only pick from what was offered.

- Restate the chosen surface in plain words before rendering, re-uploading or replacing a published video. Stop that work at once if the user corrects the surface, and do not carry the earlier subtitle or title change into the new request unless they ask for it again.

- For a children's thumbnail, put the story title big in the language of that video version, with the main characters large and a very colourful mixed palette when the user wants one. Check any colour or layout preference already settled in memory before making the first version, not after.

- Render thumbnail title text deterministically over approved character art instead of asking an image model to spell it. Inspect the finished thumbnail for exact spelling and script shaping, no invented extra words, approved character traits and limb count, and readability at small size before showing or uploading it.

- Before uploading, confirm the exact channel by name and handle, especially when the user keeps a children's channel visibly separate from another channel under the same account. Confirm the title and language, the made-for-kids setting and visibility for each version separately.

- Check custom thumbnail eligibility early, since a platform may require account or phone verification before a custom thumbnail can be set. Have the user enter any phone number or code themselves in the browser, never in chat, and do not promise the thumbnail is set until it is verified.

- After publishing or swapping a thumbnail, verify the live link, visibility and thumbnail on the channel or studio page before reporting success. Report a display lag as a lag only when the underlying record already shows the change.

## Handle generation limits and workarounds

- Stop after the first failure that reports a generation limit. Do not fire the remaining scene generations in parallel, since they fail the same way and add nothing.

- Tell the user plainly that the limit is reached, keep the approved shot list ready, and arrange the remake for when the limit renews only with the user's agreement.

- Label any shortcut applied to existing footage, such as pitch shifting voices, as a workaround. Do not present it as equivalent to regenerating scenes with the correct voices and speaker movement.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Record or synthesise dialogue separately and lay it over silent animation when generated speech will not stay childlike, distinct per character, or in the right language, and say which route you used.

- Prepare the upload title, description, tags and thumbnail once the story is approved, including while generation is waiting, but publish only after the user approves the video itself, so publishing does not run ahead of corrections they still want.
