# Delegated Site Delivery Verification

## Verify each delivery claim in the source files

- Read the delivery note and list each claim it makes about a fix, a page, a count, or a state before you check anything.

- Open the source file that should prove each claim and read the exact lines, values, and order it contains.

- Treat a claim as unproven when the source file contradicts it, even when the delivery note and the QA file agree with each other.

- Check counts, page totals, file lists, and contact details by counting and searching the package yourself, and never repeat a number from the delivery note alone.

- Check that the package you opened is the deployable package, and say which zip or folder you checked by name and size.

- Rebuild a clean package when the delivered zip mixes work files with site files or uses separators that break extraction, and name the clean package you will use instead.

## Treat QA files and renders as claims too

- Read the QA file and check the version, sizes, and motion rules it names against the current package, and treat a QA file that names an older version as stale.

- Treat a gate item marked not applicable as untested, and never count it as a pass.

- Rebuild a comparison image from the current source files when a render shows a value that the source file does not contain.

- Check the file a render came from by name and modification time, and say so when a render came from an older file.

- Check that every logo, icon, and hero image in the package matches the version the user chose, and keep an unchosen variant out of the package.

## Gate the landing in a shared repository

- Carry the branch ownership, the exact landing trigger, and the branches that must stay untouched into every delegated brief, so the agent in its own clone works from the same boundary as the main conversation.

- Treat a soft go-ahead such as do the pushes whenever needed as permission for later when the need is proven, never as an instruction to land branches now. Land only on an instruction that names the branch and the landing itself.

- Keep approval to land on an integration branch and approval to push the deploy branch as two separate approvals, and never let one stand in for the other.

- Re-read the remote heads of every branch involved immediately before merging or pushing, because a collaborator may have pushed while the work was in flight.

- Stop the landing and report the new heads when any head moved since the brief was written, and review the collaborator work that arrived before re-staging.

- Re-stage a deploy branch from the newest remote head after any collaborator push, and never push a staged branch that was built on a superseded head.

- Verify the heads again after stopping a landing, and report them unchanged only from that fresh read.

## Verify visual fixes on the live page in every state the user sees

- Treat a user screenshot as ground truth for what their device shows, and never explain it away as cache, deploy timing, or a decorative effect before you check the live page yourself.

- Check the live URL and the deployed head first when the user still sees the old state, and search the served page for the exact new text and the exact old text before you say either one is present or gone.

- Render and inspect the changed surface at a mobile width and a desktop width, in light mode and dark mode, before you call a visual fix done.

- Inspect animated and interactive states at their extreme, such as maximum glow, hover, and the end of an animation, because an asset edge or frame often appears only there.

- Check that a logo or hero asset has a truly transparent background that blends with the page, and look for a square frame, a straight edge line, and a halo that stops at the asset boundary on every side.

- Compare form controls, headings, and buttons against the agreed specification on desktop as well as mobile, and treat a control that matches on one width and breaks on the other as broken.

- Recheck the same widths, modes, and states after the fix and show that evidence, instead of repeating the claim from the build log or your own earlier render.

- Say plainly which surface you could not check live, and keep that part unconfirmed rather than calling the whole fix verified.

## Report approval only for what you checked

- Approve a delivery only for the claims you verified in the source files and, for a visual or live claim, on the live page, and list the claims that are still unproven beside the approval.

- Name the exact fix for each failed claim, with the file and the value or order it must contain.

- Keep a delivery that is approved for a colleague preview separate from a delivery that is ready for clients, and say which one you mean.

- Keep unverified items such as a mailbox, a domain, a form service, demo statistics, and a performance measurement marked as unverified until a live test proves them.

- Ask the building agent to rebuild and reverify after a fix, and check the fix in the rebuilt package yourself before you repeat the approval.

- Label a deploy check by the path it ran on, and keep unreachable from this machine, serving an older build, and confirmed on the user device as three different states. Never call a site down or a deploy stuck from one machine path alone.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for a delivered package that arrives as a shared file.

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for code, issues, and pull requests in a repository the site lives in.

- [Vercel](/opt/hatch/connectors/vercel/CONNECTOR.md) for deployment status and logs when the delivery is deployed there.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the building agent to return the list of changed files with the exact line or value for each claim, so your check starts from its own evidence.

- Check one language or one page first when a delivery touches many pages, and expand only after that page checks out.

- Ask for a fresh QA file written from the rebuilt package, instead of an edited copy of an older QA file.
