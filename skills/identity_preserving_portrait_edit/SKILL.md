# Identity Preserving Portrait Edit

## Lock the chosen base before editing

- Treat the exact file the user picked or replied to as the locked base, and work only on a copy with a new name so the chosen version stays untouched and resendable.

- Write down the fixed constraints from the brief before generating anything, such as front facing angle, pose, clothing colours, expression, background, and the final medium the portrait must read in.

- Check every candidate against that constraint list before sending it, and reject a candidate that breaks a named constraint even when it looks polished.

- Stop producing new variants, mockups, text, or layouts the moment the user narrows the scope to the portrait alone, and keep that narrower scope until the user widens it again.

## Change only what was named

- Make one named change at a time on the locked base, such as removing one mark or fixing shine in one area, and leave face shape, features, hair, clothing, and background alone.

- Prefer a local pixel edit, crop, composite, or masked inpaint over regenerating the whole portrait, because a full regeneration silently changes likeness while fixing a small detail.

- Label any full regeneration as an exploratory variant rather than a fix to the chosen version, and keep the chosen version available beside it.

- Apply a degree word such as slightly as the smallest visible step, then show that step before going further, so fuller never overshoots into a different face.

- Add a graphic, emblem, or text element by compositing it onto a copy of the locked base, and verify the portrait pixels under and around it are still the chosen portrait and not a substituted image.

## Inventory marks and settle left and right

- List every visible mark on the face before removing any, and mark each one keep or remove from the user's words and the reference photos.

- State left and right in image coordinates as well as subject terms, such as viewer left and the subject right cheek, and confirm that mapping with the user before removing a mark whose side is ambiguous.

- Keep a real identifying mark the user names, and remove only the added or unwanted marks on the remove list.

- Zoom into the edited region at full size and compare it with the same region of the locked base before claiming a mark or shine is gone.

## Verify likeness before sending

- View the result and the locked base side by side at full size, and check eyes, nose, mouth, face width, hairline, and skin texture for changes nobody asked for.

- Preview the portrait in its final medium, such as a black and white engraving effect, as a separate preview file, and check contrast and skin spots there without altering the colour base.

- Send the edited region as a zoomed crop beside the full portrait when the fix is small, so the user can judge the exact change without hunting for it.

- Say plainly when a fix did not land or the likeness drifted, and resend the untouched chosen version.

- Freeze the version the user settles on, and do not re-edit, resize elements in it, or revive dropped variants unless the user explicitly asks.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a numbered contact sheet of existing variants, plus a final medium preview of the same files, when the user is choosing between many portraits instead of generating more faces.

- Ask the user to name the one feature that looks wrong when likeness is off, and fix only that feature rather than rebuilding the whole face.
