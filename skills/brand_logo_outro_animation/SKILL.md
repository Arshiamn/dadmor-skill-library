# Brand Logo Outro Animation

## Start from the official logo asset

- Find the official logo file before generating anything, checking the brand site assets, the project repository and the brand files the user already has, and use that exact geometry as the reference.

- Never invent, redraw or round off a logo from a text description when an official asset exists, and say plainly when you cannot find the asset instead of substituting a lookalike.

- Compare the generated mark against the official asset side by side, checking silhouette, eye shape and placement when the mark has eyes, and wordmark spelling and spacing, before calling any version the brand outro.

## Keep the treatment cinematic and the geometry exact

- Put the motion, glow, particles, lighting and camera work around the exact logo geometry, so the result reads as a cinematic version of the real mark rather than a flat paste of the file.

- Reject both failure modes before sending, an invented mark with a rich treatment and the exact mark with a flat lifeless treatment, because fixing one by creating the other repeats the correction.

- Write the generation prompt from the requested treatment and the official asset together, naming what stays exact and what is allowed to move, glow or ignite.

## Lock the final frame state

- Name the final frame state before generating, including eye colour and exact eye shape when the mark has eyes, glow level, wordmark state and any mascot entrance, and treat that frame as part of the brief rather than a detail to fix later.

- Extract the frame where an element reaches its intended state, such as eyes igniting to their final colour and shape, and require that exact shape to hold unchanged to the last frame.

- Check the first frame, the ignition frame and the final frame zoomed in before sending, and reject a version whose final mark, eyes or wordmark differ from the state the user approved.

- Regenerate cleanly from the official asset and the approved final frame when the ending state is wrong, instead of compositing a patched eye, glow or mark onto the generated video, because a patch reads as artificial and drifts from the approved shape.

## Deliver and report honestly

- Deliver the standalone outro and the version attached to the main video when the user asks for both, and check the join frame and the final frame of the attached version as well as the standalone file.

- Report a generation limit or failed generation as blocked with the prompt ready to retry, and never describe a patched or earlier version as final while the clean regeneration is still pending.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Generate a still of the approved final frame first and lock it with the user before animating, when the eye shape, glow or wordmark state is the detail most likely to drift.

- Keep a one line logo lock beside the prompt, covering the official asset source, the exact geometry, the final eye state and the treatment, and reuse it unchanged on every retry.
