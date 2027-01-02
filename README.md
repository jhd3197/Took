![Took: a dragon flies past a mountain at sunset, with a road leading up to it](assets/took.webp)

<h1 align="center">Three long films. One short book. One movie.</h1>

<p align="center">
Took is a fan cut that follows the book’s 19 chapters through the three films made from it.<br>
It is 5 h 12 min long with the credits. The films are 8 h 53 min.
</p>

<p align="center">
<a href="https://fanscut.com/community/jhd3197/took/"><img src="https://fanscut.com/badge/open-in-fanscut.svg" width="196" height="40" alt="Open in FansCut"></a>
</p>

<p align="center">
Took is made with <a href="https://github.com/jhd3197/FansCut">FansCut</a>, a free app. There is no video here, only a list of times.<br>
FansCut reads it and makes the movie on your computer, from your own copies of the films.
</p>

![Where every scene comes from: film 1 gives 2 h 00 min, film 2 gives 1 h 31 min and film 3 gives 1 h 41 min](assets/scenes.svg)

## What it’s like

- **The dragon comes first.** The mountain falls, then it’s a quiet morning with a wizard at the gate.
- **The dinner plays straight through,** with no flashback in the middle.
- **The riddles in the dark are whole.** Nothing is cut from that scene.
- **It ends at home,** right after the journey, without the jump to years later. The map on the desk leads into the credits.

## What’s left out

More than three and a half hours, most of it added for the films:

- most of the pale orc’s hunt through films 1 and 2
- the wizards’ council, and everything at the dark fortress
- the love story
- the chase through the forges, and the golden statue
- a lot of the extra fighting

The [outline](outline.md) goes through it scene by scene, with notes on why. It gives away the whole story.

## What you need

- **The three films below,** each as a file on your computer or server, in the Extended edition. Discs and streaming apps don’t work.
- **[FansCut](https://fanscut.com/install/),** a free app. On Windows and Linux you need a version newer than 0.1.11, because the 0.1.11 downloads can’t build a cut. On a Mac or in Docker, 0.1.11 works too.
- **Free space:** about 40 GB for a 1080p movie, or about 90 GB to keep 4K and HDR. The movie itself takes half of that. Your films’ own size comes on top.
- **Time:** up to three hours with an NVIDIA graphics card. Without one it can take half a day in 1080p, and more than a day in 4K.

You don’t need Plex. If you have it, FansCut can put the movie there.

| | Edition | Length | In Took |
|---|---|---|---|
| [Film 1](https://www.themoviedb.org/movie/49051) | Extended | 3 h 02 min | 2 h 00 min |
| [Film 2](https://www.themoviedb.org/movie/57158) | Extended | 3 h 07 min | 1 h 31 min |
| [Film 3](https://www.themoviedb.org/movie/122917) | Extended | 2 h 44 min | 1 h 41 min |

## Make it

1. [Get FansCut](https://fanscut.com/install/). If you already have it, update it first.
2. Show it your films. It finds Plex and Radarr by itself. For a normal folder, go to **Settings**, then **Sources**. Each film needs a folder of its own in there.
3. Press **Open in FansCut** above. You can also open **Community** in FansCut and paste `https://github.com/jhd3197/took` into the search box.
4. [Check your subtitles](#subtitles), then build it. FansCut shows how long it takes and how big it gets on your computer. Your own files stay as they are.

### Subtitles

Check all three extended films before building. If the second film lacks English text subtitles, captions can disappear about 17 minutes into Episode 3 and return at the start of Episode 5.

FansCut reads embedded text or a matching subtitle file beside each source movie. If your only track is PGS or VobSub, use optical character recognition (OCR) on your own copy and check the resulting text and timing. For a source named `Film Two.mkv`, save regular English as `Film Two.eng.srt` and English with sound descriptions as `Film Two.eng.sdh.srt`. Keep the source movie’s clock. FansCut adjusts the lines as it makes the cut.

Check the barge scene and *Where the wizard went* before adding the results to your library. If a caption is missing at the barge, look near 1:14:34 in the second extended film. Some tracks group two remarks into one caption across the edit. Split that caption at the pause in your source SRT so FansCut can keep the part you hear.

### Or let your AI help you

If you have the three films, give your AI this link and ask it to help you:

```
https://github.com/jhd3197/took
```

An agent on your computer, such as Claude Code or Codex, can do the steps with you. One in a chat window can tell you what to press. [AGENTS.md](AGENTS.md) has everything it needs to know.

## More than the movie, if you want it

All of these are made from the same three films, and Took is whole without them. You make only the ones you want.

| | Extra | Length | Description |
|---|---|---|---|
| | **A short** | | |
| <img src="assets/where-the-wizard-went.webp" width="48" alt=""> | Where the wizard went | 56:26 | What he was doing while the others walked on. Took leaves this out, so here it is in one piece. It gives away the middle of the story, so watch Took first. |
| | **Songs** | | |
| <img src="assets/fireside-song.webp" width="48" alt=""> | The fireside song | 1:23 | The song from the first evening, with scenes from the journey over it. |
| <img src="assets/road-song.webp" width="48" alt=""> | The song of the road | 4:26 | From the front door to the first sight of the Mountain. |
| <img src="assets/dragon-song.webp" width="48" alt=""> | The dragon’s song | 4:56 | Fire, gold and night skies. Calm enough to leave on in the background. |
| <img src="assets/farewell-song.webp" width="48" alt=""> | The farewell song | 4:08 | Hills, rivers and the road back to the garden. For the background too. |
| | **Trailers** | | |
| <img src="assets/trailer.webp" width="48" alt=""> | Took trailer | 1:47 | How it starts, some of the way, and who is waiting at the end of it. It doesn’t say how it ends. |
| <img src="assets/trailer-wizard.webp" width="48" alt=""> | Where the wizard went, trailer | 1:28 | For the short. |
| <img src="assets/trailer-gen-z.webp" width="48" alt=""> | Took trailer, Gen Z edit | 1:08 | The same journey, told by somebody with a phone. |

The songs show pictures from all over the story, without telling it.

In FansCut they are on Took’s page, under **More from Took**, each with its own button. With Plex they go under Took, not next to it. You need a FansCut newer than 0.1.15 for this. An older one makes Took as before and doesn’t show them.

## Watch in six episodes

For a shorter evening, the [TV guide](tv/README.md) divides the journey into six episodes of about 41 to 60 minutes each. It includes six illustrations, a scene map and a place for all eight extras in Specials. Keep the complete movie for when you want to watch straight through.

## Good to know

In version 0.1.1, the barge conversation starts a little earlier in the audio. The movie's length and all six episode breaks stay the same. *Where the wizard went* restores the questions and instructions at three scene changes, adding about eight seconds. If you have an older copy, update both cuts in FansCut.

- **Other releases:** I timed it on my copies. Every cut point has a fingerprint of the sound and the picture around it, so FansCut can find the same spot in yours, even if your copy starts a little earlier or later. It does this by itself before it builds.
- **Credits:** they are the ones from film 3, with its song.

## What I want to try next

This is an idea, and it isn’t in Took yet.

- **A better picture** for the few computer-made shots that aged badly, using an AI model on your own computer.

## Tell me what’s wrong

If a cut feels off, or a scene should be in or out, [open an issue](https://github.com/jhd3197/took/issues). Use the code from the [outline](outline.md), like A17, so I know which scene you mean.

## Make your own

Fork this repository, change the cut in FansCut’s editor, export it over `fanscut.json` (the short, the songs and the trailers are in `cuts`) and put your name in `credits`. You can use the times, the notes and the drawings for anything, as long as you say where they come from ([CC BY 4.0](LICENSE)). The version to watch is on `main`. I work on the next one on `dev`.

## More to watch

[Leaf Cut](https://github.com/jhd3197/leaf) turns a long series into movies, with the recaps trimmed away.
[Waltz](https://github.com/jhd3197/waltz) follows 25 songs through 17 animated films.
[Open FansCut Community](https://fanscut.com/community/) to find cuts for your library.

## Fair play

This repository has times, notes and original drawings. It has no video, sound, subtitles or posters from the films, and please keep it that way in a fork. Took comes from my own reading of the book and the films, and isn’t copied from another fan edit.

If you like it, buy the films and read the book.

[![Back to FansCut](assets/back-to-fanscut.webp)](https://github.com/jhd3197/FansCut)
