# Hosted Static Site Patch Verification

## Prove the served page, not the local package

- Treat a local file check as preparation only, and treat the served page as the result.

- Ask the user for the served HTML source or the Network entry for the changed file, not only a screenshot of the rendered page.

- Name the exact URL, file path, and status code you expect before calling a change present.

- Wait for that served evidence before saying a fix worked, and say what is still unconfirmed when it is missing.

- Keep a patch unuploaded and a patch uploaded but unverified as two different states, and never collapse them into one claim.

- Work through the user's browser and Network tab when you cannot reach the host yourself, and say plainly that your own check did not run.

## Put content in the served HTML

- Put visible text in the served HTML itself when the user must see it on first load.

- Treat JavaScript injected text as present only after the script file is confirmed served and executed on the live page.

- Check both the initial HTML and the client navigation file when the site uses client navigation, so a sentence does not vanish on internal navigation.

- Give a JavaScript injected block the same marker as the HTML block, so the script adds it only when the HTML block is absent and never duplicates it.

- Ask the user to hard refresh and to check the sentence in the served page, not in the patch file.

## Remove dead image sources

- Remove a picture source for a format that is not on the server, instead of expecting the browser to try the next source.

- Remember that a browser chooses a picture source by supported type, and a missing file for that chosen type leaves the image blank rather than falling back.

- Check the Network tab for the exact image request, and treat a 404 for the chosen format as the cause when no later format is requested.

- Order the remaining sources from the newest supported format to the oldest, and keep the final image element as the last resort.

- Verify the changed image on the served page after upload, and do not infer it from the local file or from an older cached image.

## Keep server config and permissions in the patch

- Put every server side fix, such as a directory index rule, into the patch package itself, so a later full upload cannot erase it.

- Warn the user before a full upload that it will overwrite any fix that exists only on the server.

- Distinguish an editor temp copy from the server file, and confirm a server edit by its server modification time or by a fresh served request.

- Check folder permissions separately from file permissions, because a folder that only its owner can enter blocks the web server even when the file inside is readable.

- Ask for folder and file permissions for the changed paths together, and ask for the same check on shared folders such as image, asset, and audio folders when several files fail together.

- Do not present a permission change as a code change, and do not present a code change as a permission fix.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a small patch of only the changed files when a full upload would risk overwriting server fixes or losing a working state.

- Offer a single direct test URL for one image, one stylesheet, or one page, so a failure narrows to one file instead of the whole site.

- Ask the user to test one language or one page first when a patch touches several languages, and expand only after that page serves correctly.
