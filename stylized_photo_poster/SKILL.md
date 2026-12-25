# Stylized Photo Poster

## Settle the exact text before generating

- Invent a title or tagline only when the user leaves them open. Never invent people's names for starring, producer, director or similar credits. Ask for the names first when the user wants a full credit block, and otherwise omit any credit line whose name the user has not given.

- List every piece of visible text the finished image may carry, such as the title, tagline and each credit line, with its exact wording and spelling. Pass that list to the image tool as the complete text allowed in the image.

- Treat a named style or era, such as a Japanese movie poster, as visual style only. State in the prompt which language and script all visible text must use, and that no other script, decorative lettering or pseudo-text may appear anywhere, including vertical text, corners, seals, signs and small print.

- Transliterate names the user dictates in another script carefully into the script the image will use, and keep that spelling fixed for every later edit.

## Generate, then read the whole image before showing it

- Keep the people in the source photo recognisable and follow the layout, aspect ratio and placement the user specified.

- Inspect the generated image with `muse.read` before presenting it. Read every text region, including the edges, corners and smallest print, and check each word against the allowed text list.

- Fix any unwanted script, gibberish small print, invented name or misspelling with a targeted edit before showing the image. Do not present a version that still contains text the user did not ask for and wait for the user to catch it.

## Apply corrections as text-only edits

- Change only the text the user corrected and keep the people, layout, colours and every approved word unchanged. When the user says only the credits they dictate may appear, remove every other credit line rather than adding the new ones beside the old ones.

- Re-inspect the edited image the same way, checking the replacement names letter by letter against what the user dictated.

- Echo the final visible text in your reply so the user can confirm the spelling without zooming into the image, then offer a different title or style only briefly.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Generate the artwork with no text at all and add the title and credits afterwards when exact spelling matters more than painted lettering, since typeset text can be checked and changed without regenerating the picture.
