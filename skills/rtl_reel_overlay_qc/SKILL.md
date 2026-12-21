# RTL Reel Overlay QC

## Keep generated video free of RTL text

- Ask a video generation model for clean footage with empty space where text will sit, and never ask it to render Persian or other RTL words.

- Add every RTL string in the edit as a real text layer with a font that shapes the script correctly, so the words stay editable and exact.

- Keep the script, the caption list and the timing list in one place, verify that list against the audio when the captions transcribe speech, and treat the verified list as the source every frame is checked against.

## Verify the transcript against the audio

- Check every subtitle word against the spoken audio before rendering, not only against your own script, because a wrong transcript renders perfectly and still ships wrong.

- Listen again to words that sound close to another word, to stretched final words, and to short interjections, and write the spelling the voice actually uses, including repeated letters the user wants kept.

- Compare the rendered captions with the word timed list from the audio, so timing sync and wording are checked as two separate things.

- State plainly when you cannot hear the audio well enough to verify a word, and ask for that one word instead of guessing it into the render.

## Read every string in extracted frames

- Extract at least one full-size frame inside each caption interval and one frame at each caption change, then read the text in those frames yourself with `muse.read`.

- Compare each rendered string character by character with the verified list, and reject the render when a word is garbled, reversed, missing, or shaped wrong.

- Check that no caption repeats, lingers into the next beat, or sits over the subject, the wordmark, or the platform interface area.

- Check the wordmark and logo in the same frames for stray dots, cropped letters, colour shifts, and edges that were not in the source asset.

- Size any text background box to fit the text with small even padding, or drop the box, and check font weight and colour contrast against the brightest and darkest frames behind it.

## Size a watermark by the frame

- State watermark size as a share of frame width and its gap from the frame edge before rendering, so small means a measured size and not a guess.

- Halve the size and close the gap when the user repeats that it is still too big or too far, instead of shrinking by a small step that needs another round.

- Deliver a version without the watermark beside the watermarked one when placement is still being decided, and use the exact brand asset with no background when the user names one.

## Show the real product in a demo reel

- Capture the real screens yourself when a reel demos a site, template or app. Run the template or open the product, capture at phone size the screens that prove each claim the reel makes, and build the scenes from those captures.

- Never ship cover art, stock imagery or a mockup as the demo scenes and then ask the user to supply a screenshot. A placeholder scene presented as the deliverable puts your capture work on the user.

- State plainly what still does not move or is not real, such as a static mascot or a slow zoom over stills, in the same message that delivers the reel.

## Audit pacing before sending

- Measure the silence gaps and the total duration, and compare both with the brief before you send the render.

- Trim or fill a pause that carries no beat, and keep a deliberate pause only where the script names it.

- Confirm the hook lands at the time the brief names, including a hook that must start on the first frame or the first beat.

- Re-extract frames and re-measure after every fix, and send the new render only when the same checks pass on the new file.

- Report what you checked in the frames and what you could not check, such as audio you cannot hear, instead of calling the reel finished from the render log alone.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Render one caption style test frame before the full reel when the font, colour, or box treatment is new, and lock the style from that frame.

- Send a contact sheet of the checked frames beside the reel when the user judges by eye, so a text defect is visible without scrubbing the video.
