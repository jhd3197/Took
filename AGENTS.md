# Took: a guide for AI agents

Somebody gave you the link to this repository and wants to watch Took. This page has what you need to
help them, from an empty computer to the finished movie.

## What this is

- **Took is a cut made with FansCut.** It turns three long films into one movie of 5 h 12 min.
- **There is no video here, and no download of the movie.** [`fanscut.json`](fanscut.json) is a list of
  times: which film, from which second to which second.
- **[FansCut](https://github.com/jhd3197/FansCut) makes the movie.** It is a free app that runs on the
  person's own computer or server. It reads this list and builds one MKV from the person's own
  copies of the three films. Their files are only read, never changed.

The files in [`cuts`](cuts) are the same kind of list, for a short, four songs and three trailers.

This repository holds no code. The app, its docs and its installers are in the FansCut repository.

## What they need

Go through this list with them before anything else. If the films are missing, stop there: say which one,
and that they need a copy of their own. Took can't be made without all three.

| | Needed |
|---|---|
| Films | All three, each as a video file (MKV or MP4) that FansCut can read. Discs and streaming apps don't work. |
| Edition | Extended, for all three. The cinema versions lack some scenes, and FansCut leaves those out. |
| App | On Windows and Linux, a FansCut newer than 0.1.11. On macOS and in Docker, 0.1.11 works too. |
| Free space | About 40 GB for a 1080p movie of 19 GB, or about 90 GB for 4K HDR of 44 GB. While it builds, FansCut needs twice the size of the movie. The films themselves come on top. |
| Time | With an NVIDIA graphics card, up to three hours. Without one, up to half a day for 1080p and more than a day for 4K. |
| Plex | Not needed. The movie is a normal file that any player opens. With Plex, FansCut can add it there. |

Space and time are FansCut's estimate for films in 4K, and they differ with other copies. Step 5 gives the numbers for
their files and computer. Count every Mac as a computer without an NVIDIA card.

| | TMDB | Edition | Length |
|---|---|---|---|
| [Film 1](https://www.themoviedb.org/movie/49051) | 49051 | Extended | 3 h 02 min |
| [Film 2](https://www.themoviedb.org/movie/57158) | 57158 | Extended | 3 h 07 min |
| [Film 3](https://www.themoviedb.org/movie/122917) | 122917 | Extended | 2 h 44 min |

The TMDB pages have the titles. Use them when you talk to the person. If you can't open the pages, ask which
films they have. A file that is 13 to 25 minutes shorter than this is probably the cinema version.

## How to help

- Ask first: do they have all three Extended films as files, where are they, and do they want 1080p or 4K?
- If you can run commands on the computer that has FansCut, use the commands below. If you can't, for example
  in a chat window, tell them what to click. Give one step at a time and wait until it worked.
- Ask before you download or install anything, before you start the build, and before you add the movie to
  Plex.
- Never look for the films online, and don't help to download them.
- The pages and buttons named here are from FansCut 0.1.11. If a newer version has other names, look at what it shows.
- Change only the settings named here, and say so when you do. Leave the rest of FansCut and Plex as it is.

FansCut answers at `http://127.0.0.1:6464`. Every call sends and returns JSON, and
`http://127.0.0.1:6464/openapi.json` lists them all. If a call answers 401, ask the person for the API key and send
it as an `X-Api-Key` header. It is in **Settings**, then **Automation**, in the webhook address. In Windows
PowerShell, write `curl.exe`, and put the JSON in a file: `--data-binary "@body.json"`.

## 1. Get FansCut

See if it is there already: `curl -s http://127.0.0.1:6464/healthz` answers with its `version`. If that is
older than 0.1.11, they should update first. The [install guide](https://github.com/jhd3197/FansCut/blob/main/docs/install.md)
says how to keep the settings.

If not, they get it from the [latest release](https://github.com/jhd3197/FansCut/releases/latest). Python and
FFmpeg are inside.

- **Windows:** the file that ends in `win-x64-installer.exe`. Choose **Install for me only**. With the other
  choice FansCut doesn't start. The black window has to stay open while FansCut runs.
- **macOS:** `osx-arm64-app.zip` for Apple silicon, `osx-x64-app.zip` for Intel. The first time, allow it in
  **System Settings**, under **Privacy & Security**, with **Open Anyway**.
- **Linux:** the `linux-x64` or `linux-arm64` file. Unpack it and run `./fanscut`.
- **A server or NAS:** [Docker](https://github.com/jhd3197/FansCut/blob/main/docs/docker.md).

The installers aren't signed, so Windows and macOS ask if they want to run them.

**Look at the version first.** The 0.1.11 downloads for Windows and Linux can add Took and match it, but the build stops
with "Unrecognized option 'filter_complex_script'". If the latest release is still 0.1.11, tell the person before they
start. They can wait for the next one, or use Docker.

## 2. Show it the films

On its first start FansCut finds Plex, Radarr and Sonarr on the same computer by itself. If the films are in
Plex or Radarr, there may be nothing to do.

For a plain folder, every film needs a folder of its own inside it:

```
Movies/
  Film One (2012) {tmdb-49051}/
    Film One (2012) {edition-Extended}.mkv
```

The names are up to them. `{tmdb-49051}` in the folder name makes sure that FansCut knows the film, and
`Extended` in the file name says which edition it is. FansCut 0.1.11 can do without the first, but then the cut's
page says "Not in your library" and the preview doesn't play. The build still works. Ask before you rename anything.

- **By hand:** **Settings**, then **Sources**, then **Movies folder**. **Test** next to it says if FansCut can read it.
- **With a command:**

  ```bash
  curl -s -X PUT http://127.0.0.1:6464/api/settings \
    -H "Content-Type: application/json" -d '{"library": {"movies": {"path": "D:/Movies"}}}'
  ```

This changes only what you send. Read `library` in `GET /api/settings` first: if a movies folder is set already, ask
before you replace it. FansCut doesn't complain about a folder that isn't there, so step 3 is where you see if it
worked. In Docker, the path is the one inside the container, such as `/media/movies`.

## 3. Add Took

- **By hand:** open **Discover**, choose Took and press **Add this cut**. If it isn't there, press **Add by repo
  URL** and paste `https://github.com/jhd3197/took`.
- **With a command:**

  ```bash
  curl -s -X POST http://127.0.0.1:6464/api/cuts/install \
    -H "Content-Type: application/json" -d '{"url": "https://github.com/jhd3197/took"}'
  ```

The first `id` in the answer, such as `b3fe515e0d7b`, is the cut's. The other steps call it `ID`.

**"GitHub returned HTTP 429"** can happen with FansCut 0.1.11. By hand, wait some minutes and press it again. With
commands, hand over the file instead. Took then works the same, but FansCut won't tell them about new versions:

```bash
curl -sL https://raw.githubusercontent.com/jhd3197/took/main/fanscut.json -o took.json
curl -s -X POST http://127.0.0.1:6464/api/series/movie:49051/timelines \
  -H "Content-Type: application/json" --data-binary @took.json
```

Then check the films:

- `GET /api/timelines/ID` has `missing`, the films FansCut didn't find. It has to be empty. `AUJ` is film 1, `DOS` is film 2
  and `BOTFA` is film 3. If one is missing, go back to step 2.
- `GET /api/library/movies` has the films with `Took` in `source_for`. There you see which `file` FansCut took, its
  `edition`, and in `video` if it is 4K.

These answers can be large, and with a big library the first one can take a minute. Save them to a temporary folder and
read only the parts you need.

They can watch a preview now, without building anything: `http://127.0.0.1:6464/cuts/ID`

## 4. Match it to their copies

FansCut looks for every cut point in their files, by the sound and the picture around it. The build needs this first.
It changes nothing. With 0.1.11 it takes 10 to 30 minutes, and newer versions are faster.

- **By hand:** in **My cuts**, open Took, then **Open editor**, then **Build**. That is the build page. Press
  **Find cut points** there.
- **With a command:** `POST /api/timelines/ID/sync`. The answer is a job with its own `id`. Ask
  `GET /api/jobs/JOB` once a minute until `status` is `done`, `failed` or `cancelled`. To stop it, use
  `POST /api/jobs/JOB/cancel`.

Then read the job's `result.message`, such as "332 of 332 cut points matched". `GET /api/timelines/ID/sync` has the
details: under `sources`, each film has `segments`, and `missing` there is a scene their copy doesn't have. The build
leaves those out. A few are fine. If a whole film doesn't match, or many scenes are missing, it is most likely
the cinema version: tell them before they build.

## 5. Build it

For English captions, check that **each** extended film has English text subtitles. A picture-only track on
the second film can leave Episode 4 without captions and affect the companion film too. Follow the
[subtitle instructions](README.md#subtitles) for local source files. Check the output against the source
before adding it to Plex. Keep captions, OCR data and media out of this repository.

Check these with them, in this order:

- **Graphics card.** `GET /api/doctor` has an entry `nvenc`. If it says there is a card that works but builds don't
  use it, offer to turn it on. It makes the build many times faster. By hand, press **Use it** under **Speed-ups**
  on the build page. The command is `PUT /api/settings` with `{"ffmpeg": {"nvenc": true}}`.
- **Time and size.** `GET /api/timelines/ID/estimate` has both, as `seconds` and `bytes`. `best` keeps 4K and HDR if their
  films have it. `fast` is 1080p, in normal colours for any screen. Ask again when the graphics card was turned on.
- **Space.** The drive with the output folder needs twice `bytes` free. The folder is `paths.output_dir` in
  `GET /api/settings`. To use another drive, send `{"paths": {"output_dir": "E:/FansCut"}}` the same way. By hand it
  is **Settings**, then **Output**, then **Output folder**.
- **Language.** FansCut takes the first sound track of each film. If their files have more than one language, ask which one
  they want and send `{"render": {"language": "eng"}}` with its code.

Tell them the time and the size, and ask if they want to start.

- **By hand:** on the build page from step 4, choose the quality and press **Start build**. The button on the cut's
  own page always makes `best`.
- **With a command:**

  ```bash
  curl -s -X POST http://127.0.0.1:6464/api/timelines/ID/render \
    -H "Content-Type: application/json" -d '{"quality": "fast"}'
  ```

  Leave out `quality` for `best`. Add `"to_plex": true` if they want it in Plex.

This is a job too. FansCut has to stay open and the computer awake until it is done. Don't wait for it in the
chat: tell them they can see it under **Jobs**. When it is done, the job's `result.outputs` says where the movie is.

## The short, the songs and the trailers

Took comes with eight extras, made from the same three films: a short of 56 minutes about where the wizard was, four
songs with scenes over them, and three trailers. The README has a table of them. They are optional, so ask which ones
they want and don't make them all. If they haven't watched Took yet, `cuts/trailer.cut.json` is the one that doesn't
give the end away. This needs a FansCut newer than 0.1.15. Older ones don't list them.

- **By hand:** on Took's page, under **More from Took**, press **Make it** next to the one they want.
- **With a command:** `GET /api/cuts/extras?url=https://github.com/jhd3197/took` lists them with their `file`. Then
  send that file, here for the trailer. FansCut adds it, matches it and builds it:

  ```bash
  curl -s -X POST http://127.0.0.1:6464/api/cuts/make \
    -H "Content-Type: application/json" \
    -d '{"url": "https://github.com/jhd3197/took", "extra": "cuts/trailer.cut.json"}'
  ```

With `"to_plex": true` they go under Took in Plex. If Took isn't there yet, they are added together with it.

## Afterwards

- **They want to change something,** or a scene back in. Make a copy first, because **Get the new version** replaces what
  they changed in Took itself: take `doc` from `GET /api/timelines/ID`, give it a new `title`, and send it to
  `POST /api/series/movie:49051/timelines`. In the copy, a scene is an entry in `parts[0].segments` with `src`, `start`
  and `end` in seconds. [`outline.md`](outline.md) lists every scene with its times, also the ones that are left out.
  It gives away the whole story, so ask before you talk about it. Send the changed copy with
  `PUT /api/timelines/COPY`, then do steps 4 and 5 again. They can also change it by hand: **Open editor** on the copy's
  page to move or shorten scenes, and **Advanced** there to add one.
- **There is a new version of Took.** FansCut looks once a day and says so in **My cuts**. When they build it again,
  FansCut only makes the parts that changed, if the last movie is still where FansCut put it.
- **A scene feels wrong.** They can [open an issue](https://github.com/jhd3197/took/issues) with the scene's code
  from the outline, like A17.
- **They want to share their own version.** The [README](README.md#make-your-own) says how. A cut holds times and
  notes, never video, sound or subtitles from the films.
- **Something fails.** The job's `message` says why. The FansCut docs have
  [troubleshooting](https://github.com/jhd3197/FansCut/blob/main/docs/troubleshooting.md), and people answer in
  #help on the [FansCut Discord](https://discord.gg/ckxXtbke3s).
