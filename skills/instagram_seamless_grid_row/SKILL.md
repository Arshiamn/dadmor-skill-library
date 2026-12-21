# Instagram Seamless Grid Row

## Settle the surface and geometry first

- Confirm whether the user means one carousel post or a row of three profile grid posts, and restate which post sits in the centre before designing anything, because the two surfaces need opposite layouts.

- Look at the existing profile posts before the first design and match their palette, typography and motif, instead of designing side posts in a new style and checking the page only after rejection.

- Build one continuous banner at 3240 by 1440 and slice it into three 1080 by 1440 tiles, because the profile grid shows a 3 to 4 crop and square tiles get cropped out of alignment.

- Show a mock profile grid screenshot with the three tiles in place before calling the row ready, so the user judges the row as it will sit and not as three separate images.

## Continue the centre scene across the seams

- Treat the side posts as the explanation of the centre video extended sideways, not as two new posters, and avoid repeating the same character in all three tiles unless the user asks for that.

- Extend the centre background itself into both side tiles, with its colours, panels, icons or pages cut in half at a seam and completed in the neighbouring tile, so the row reads as one long post.

- Keep the centre tile locked as the exact grid crop of the video cover, never a regenerated lookalike, and say plainly when a generated banner has rebuilt the centre instead of reusing it.

- Deliver the reel cover at 1080 by 1920 with the centre tile locked in the middle of the frame and the background extended above and below, and tell the user to keep the grid crop centred and unmoved when publishing.

- Zoom into both seams and every icon before sending, checking that lines, waves and panels connect across the cut and that no icon is malformed, because a flawless claim at preview size hides both.

## Place text where it can be read

- Put text only in empty areas of the banner, away from seams and never over artwork, icons or panels.

- Give text a dark backing, highlight or art type treatment whenever the background lowers contrast, and check it at grid thumbnail size rather than full size.

- Check every word against the approved wording before sending, including the exact service term the user uses, because a near synonym on a slide still reads as a mistake.

- Keep the version the user called better as the base and change only the named tile, text or icon, instead of regenerating the whole banner for a local fix.

## Respect the source resolution

- State the source pixel width of each tile before promising quality, because slicing a small banner leaves each tile with only a third of its width.

- Do not claim an upscale made small text sharp when the source tile is only a few hundred pixels wide, since detail that was never captured cannot be recovered by a larger output size.

- Rebuild only the text boxes crisply on top of the approved artwork when text stays pixelated after upscaling, and leave the rest of the image untouched.

- Compare side tiles against any higher resolution slides before delivery, because slides generated at full size can look sharp while sliced side tiles stay soft.

## Publish so the row survives

- Give the publishing order in reverse, right tile first, centre video second and left tile last, because the newest post lands on the left of the grid.

- Warn before the next post goes up that a new post shifts the row and breaks the banner, and give the pin order as right, centre, then left so the last pin lands on the left and the row stays locked at the top.

- Write a distinct caption for each tile in the set instead of reusing one offer list three times, and check the set side by side for repeated openings and repeated lines.

- Write alt text with the service and search terms a person would type, not only a visual description of colours and icons, and keep one alt text per image including second slides.

- Say when the live grid cannot be verified, for example behind a login wall, and ask for a screenshot instead of calling the alignment checked.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for reading the profile and its existing posts before designing, and for publishing when the user asks.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Generate the banner at the full 3240 by 1440 size or larger from the start, so each sliced tile starts at full resolution and no upscale or text rebuild is needed.

- Hand the user a prompt plus the locked centre crop when another image tool will build the banner, and state in the prompt that the centre must stay identical and text must stay away from the seams.
