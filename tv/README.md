# Took as a TV show

Watch [Took](../README.md) in one sitting or pick a stopping point along the road. Season 1 follows the whole film in six episodes. The companion film, four songs and three trailers go in Specials.

The [episode map](episodes.json) gives you the scene ranges, artwork and playlist order for a manual setup. The six breaks follow the edit and differ from the film’s embedded chapters. FansCut’s `chapters add` command reads embedded chapters and cannot import this map.

## Season 1

<p align="center">
  <a href="art/S01E01.jpg"><img src="art/S01E01.jpg" alt="An Unexpected Gathering" width="32%"></a>
  <a href="art/S01E02.jpg"><img src="art/S01E02.jpg" alt="Beyond the Valley" width="32%"></a>
  <a href="art/S01E03.jpg"><img src="art/S01E03.jpg" alt="The Forest Path" width="32%"></a>
</p>
<p align="center">
  <a href="art/S01E04.jpg"><img src="art/S01E04.jpg" alt="The Lonely Mountain" width="32%"></a>
  <a href="art/S01E05.jpg"><img src="art/S01E05.jpg" alt="At the Gate" width="32%"></a>
  <a href="art/S01E06.jpg"><img src="art/S01E06.jpg" alt="The Road Home" width="32%"></a>
</p>

| Episode | Title | Segments | Opening scene | Approximate length |
|---|---|---|---|---|
| [S01E01](art/S01E01.jpg) | An Unexpected Gathering | 1–16 | A01 | 56 min |
| [S01E02](art/S01E02.jpg) | Beyond the Valley | 17–38 | A20 | 47 min |
| [S01E03](art/S01E03.jpg) | The Forest Path | 39–65 | A41 | 48 min |
| [S01E04](art/S01E04.jpg) | The Lonely Mountain | 66–99 | D14 | 59 min |
| [S01E05](art/S01E05.jpg) | At the Gate | 100–134 | B02 | 41 min |
| [S01E06](art/S01E06.jpg) | The Road Home | 135–166 | B30 | 60 min |

The **Took · Season 1** playlist plays these six episodes in order. Together they use all 166 segments of the [movie recipe](../fanscut.json) once, including its end credits. A separate listing for the complete film is optional.

## Specials

| Episode | Title | Type |
|---|---|---|
| S00E01 | [Where the wizard went](../cuts/where-the-wizard-went.cut.json) | Companion film |
| S00E02 | [The fireside song](../cuts/fireside-song.cut.json) | Song |
| S00E03 | [The song of the road](../cuts/road-song.cut.json) | Song |
| S00E04 | [The dragon's song](../cuts/dragon-song.cut.json) | Song |
| S00E05 | [The farewell song](../cuts/farewell-song.cut.json) | Song |
| S00E06 | [Took trailer](../cuts/trailer.cut.json) | Trailer |
| S00E07 | [Where the wizard went, trailer](../cuts/trailer-wizard.cut.json) | Trailer |
| S00E08 | [Took trailer, Gen Z edit](../cuts/trailer-gen-z.cut.json) | Trailer |

The companion film reveals part of the main story. Watch Season 1 first if you want to avoid spoilers.

## Set up Plex

1. **Check the edit.** The map follows [this revision](https://github.com/jhd3197/took/tree/c0323a1901d79e7e2ece962081aca32c4f1026cc) of the movie, about 5 h 12 min. Count from 1 in `parts[0].segments` and include both ends of each range. Version 0.1.1 fixes the start of a line in Episode 4 and keeps all six episode boundaries. Check the opening and closing scene codes if you have an older cut.
2. **Prepare your files.** [Check English subtitles on each source film](../README.md#subtitles) before you build. If you split an SRT file, use the actual split times from your player. Plex needs a playable file per episode. Use the reference times in the map to check the breaks against your own movie. If splitting without re-encoding, choose nearby keyframes that preserve the dialogue. End each episode exactly where the next starts and adjust subtitle times to match. Keeping the movie and separate episodes can take about twice the space of the movie alone.
3. **Add the show.** Keep the complete movie in your Movies library. In a separate TV library, name the episode files like `Took/Season 01/Took - S01E01.mkv`. Put any extras you made in `Took/Season 00/` using names like `Took - S00E01.mkv`.
4. **Choose the artwork.** For a local thumbnail, put `Took - S01E01.jpg` beside the matching video. Use the images above for the six episodes, or choose your own stills. The map points to the [show, season and Specials artwork](../assets) using paths relative to this folder.
5. **Play the story in order.** After Plex scans the show, add the six Season 1 episodes in order to a playlist named **Took · Season 1**. Leave Specials out. For uninterrupted playback, choose the original movie.

## Credits

The edit, scene descriptions and original illustrations come from [Took by jhd3197](https://github.com/jhd3197/took), shared under [CC BY 4.0](../LICENSE). This adaptation groups the scenes into six episodes and adds episode summaries and six illustrations made with built-in ImageGen using the original drawings as style references. It contains no film clips, soundtrack, subtitles, server settings or executable code.
