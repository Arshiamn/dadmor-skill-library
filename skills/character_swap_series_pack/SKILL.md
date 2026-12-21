# Character Swap Series Pack

## Match the reference form before inventing a costume

- Read the reference video frame by frame and name the character form first, including body shape, proportions, head and torso separation, limb size, render style and surface finish.

- Transfer only the mascot identity markers onto that form, such as mane shape and colour, eye colour and body colour, unless the user asks for a costume or a different form.

- Do not dress the mascot in invented props, accessories or a workplace outfit when the reference character is defined by its body form, and do not import a render style from a comparison the user mentioned in passing when the reference itself looks different.

- Check the generated sheet against a reference frame and the mascot reference before sending it, comparing form and each identity marker separately, because a sheet can pass on form and still fail on hair colour.

- Fix one named mismatch at a time on the version the user approved, and recheck the traits that were already right so a hair fix does not drift the colour or the form.

## Keep a pair of characters locked together

- Give each character in a pair its own skin or body colour lock as a hex code, sampled from the approved canonical image when no code exists yet, and state that code in every sheet prompt and every video prompt for that character.

- Keep a nonhuman mascot body in its locked colour in every view, and reject any sheet where arms, legs or torso drift to human skin colour under a costume.

- Match the pair scene by scene, so when the reference changes outfits the partner outfit changes with it in the same style and palette, instead of dressing one character for the scene and leaving the other in a default look.

- Check head, tail, mane or hair, bow or accessory and body colour as separate items on the partner sheet, because the main character passing says nothing about the partner.

- Drop to one clean unclothed base view when a multi angle sheet turns muddy or inconsistent, rather than sending several views that disagree with each other.

## Write the swap prompt against the sheet

- State in the prompt that only the performer changes and that motion, timing, camera, scene, lighting and scale stay exactly as the reference.

- Describe the desired form positively and in the same words the approved sheet uses, so the sheet, the front view and the prompt cannot drift apart.

- Search the negative prompt and the main prompt for any word that negates the desired form, and remove it before delivery, because a negative term naming the target shape pushes the model away from that shape.

- Deliver the full sheet, a clean front view for the swap input, and the prompt file together, and say which image goes in which input slot.

- Render the finished edit yourself when the user hands you the source video, instead of delivering a transparent overlay or layout preview for them to apply.

## Write lines for this exact video

- Watch the actual video before writing its caption, and ask for the file when it is not in reach instead of captioning from the title or a guess at the scene.

- Research captions on similar edit reels of the same character before the first list when the episode swaps in a known character, and build the options from the lines those reels actually use instead of inventing a literary version first and researching after rejection.

- Write overlay, caption and pinned comment lines from what happens in this video, naming its character, prop, move or payoff, and reject any line that would fit a different episode unchanged.

- Keep each line very short and in the register the user asked for, and match the language of the line the user already chose for the video instead of defaulting to a literary sentence in another language.

- Treat each episode as its own text decision, and do not carry an overlay, caption style or pinned comment from the previous episode into the next one unless the user asks for it again.

- Change register, not just wording, after two rejections in a row, and say what changed, because a third list in the same register repeats the failure the user already named.

- Offer a small set with one clear recommendation, and stop adding publish pack extras the user did not ask for while they are still iterating on the video itself.

- Reject any line that reads like a motivational poster or a sentimental summary of the character, and prefer a dry, specific line tied to the scene, the series number or what the mascot does in the video.

- Start from the exact line the user supplies and optimise or merge it, keeping its facts and structure, instead of replacing it with a fresh list.

- Translate a feeling or meaning the user names into a concrete scene image in fresh words, and do not paste their exact phrase into the caption unless they supplied it as the caption line itself. Carry any tone modifier they add, such as a little romantic, into that image instead of repeating the label.

- Carry a banned emoji or word forward for the rest of that episode once the user bans it, and check the final caption and hashtags against that ban before sending.

- Check the account can use a format before recommending it, including follower count and trial reel eligibility, and state the recommendation as conditional when eligibility is unknown instead of naming a format the account cannot post.

- Put a new character introduction at the end of the caption when the user asks for a short intro, keeping the hook or quote first, and offer poet or famous quote options in the languages the user named when they ask for that register.

- Count hashtags against the cap the user states and keep only relevant trending tags for their audience, dropping brand, character and meme tags when the user says those waste the slots.

## Make a transparent sticker that sits on the edge

- Crop the transparent file tight to the alpha bounding box, because a half empty canvas makes the sticker land small and off centre on a story.

- Composite the cutout over a dark and a light background and zoom into the edge before sending, rejecting any white jagged halo left by background removal.

- Push the cut edge flush with the file edge for a peek sticker that comes out of a corner, and deliver left and right versions when the corner is not settled.

- Avoid a heavy default background removal model on a small machine when a lightweight model or a solid background flood fill can do the cut, because a gigabyte model download can exhaust memory and leave no file at all.

- Verify the delivered file really carries alpha and say plainly when only the opaque version is ready, instead of sending a flawed transparent file as finished.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Generate the front view alone first when the form is unusual, and lock it with the user before building the full sheet and prompt pack around a form they may reject.

- Keep a one line form lock per episode, covering body form, render style and identity markers, and paste it unchanged into the sheet prompt and the swap prompt.
