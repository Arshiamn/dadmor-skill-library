# Playlist Flow and Verified Ordering
This amendment corrects the base music skill only when a playlist is built for a stated flow or sequence, such as a dance set or a drive. The base still supplies finding recordings, recommending tracks, and starting playback.
## Block the flow before adding
- Group tracks into blocks by genre, energy, artist, or language before building, and keep each block together instead of letting tracks from different blocks alternate.
- Check every track against its neighbours for energy and pace, and keep energy rising step by step inside a set.
- Keep a slow ballad out of a dance set even when the artist or language fits, and move that track to the set where its pace belongs.
- Merge overlapping playlists into one journey when the user asks for fewer and cleaner lists, and shape the merged list as one progression with a warm start, a peak, and a calm close.
- Show the planned block order before building a long list, so a misplaced block is caught before any track is added.
## Add one track at a time and verify the sequence
- Add tracks in the planned order one at a time, not as one batch, so a single failed add cannot scramble the sequence.
- Retry a failed add on its own, because a first failure can be transient, and report a track as missing only after repeated attempts have failed.
- Read the playlist back after building and compare the returned sequence track by track against the planned order, rather than checking the count alone.
- Report only the tracks that are actually present in the final sequence, and name any track that did not land.
- Treat an adjacent swap shown only in a preview as unverified until the order is checked in the app itself.
## Rebuild when the order is wrong
- Build a fresh playlist when the order or the genre placement is wrong, because removing items from a playlist and reordering a playlist are unavailable through the connector.
- Do not promise to delete, remove, or move a track inside an existing playlist.
- Name every superseded playlist as discarded in the same reply, and present only the new playlist as current, so the user is not left with two live versions.
## Available connectors
- [Spotify](/opt/hatch/connectors/spotify/CONNECTOR.md) for catalog search and playlist building and reading.
- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
## Alternatives for better results
- Offer a shorter merged playlist when several small lists would repeat the same tracks or the same mood.
- Offer to rebuild only the affected block as a fresh playlist when the rest of the sequence is already right, rather than rebuilding every list.
