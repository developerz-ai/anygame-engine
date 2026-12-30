# 🎬 67. Cutscenes, dialogue and video

**Write the script. The engine stages it, and every key it places can be changed.** A scene is text: who speaks, how they feel, what must be true afterwards. Cameras, gestures, light and timing come from rules, and a director can override any of them.

Planned design as of 2026-12. Linked facts were read on 2026-12-30. Patent notes are not legal advice.

## Choose the cheapest kind that works

| Kind | Best when | Cost |
|---|---|---|
| **Story in the place itself** | History, mood | Low |
| **Talk while playing** | Co-op, pace, open worlds | Low |
| **Text or comic panels** | Small team, story still changing | Lowest |
| **Staged by rules** | Hours of conversation | Low per minute |
| **Playable scene** | The player must feel it | Medium |
| **Directed by hand, in the engine** | The few moments people remember | High |
| **Video file** | Real actors, logos, a screen inside the world | Disk space |

Remedy's developers liked [comic panels because a plot change cost a day or two](https://www.gamesradar.com/making-of-max-payne-20th-anniversary/), not weeks. A film-like version can come later, from the same script.

## A scene is a script

```lua
ag.scene "the_debt" {
    cast  = { mara = "innkeeper", you = "player", bird = ag.spawn "raven" },
    where = "mill_kitchen",
    mood  = "tense, one lamp",

    script = [[
        mara (tired):      You came back. I had stopped setting a plate.
        bird: taps the window twice
        you:
            - I brought the money.      -> paid
            - I need one more day.      -> late
        mara (quiet, looks away):  The river does not wait, and nor do they.
    ]],

    after = {
        paid = { ag.take("coins", 40), ag.remember "debt_paid" },
        late = { ag.remember "debt_late" },
    },
}
```

| The author wrote | The engine makes |
|---|---|
| Who speaks, in which mood | Shots, eye lines, gestures, faces, pauses |
| `looks away` | An additive movement on top of the pose |
| Choices | Buttons, keys, a test for each branch |
| Lines | Text keys, subtitles, voice slots, lip movement |
| `after` | Changes that happen exactly once |

**This is proven.** The Witcher 3 staged [over 35 hours of dialogue scenes](https://www.pcgamer.com/most-of-the-witcher-3s-dialogue-scenes-was-animated-by-an-algorithm/) from a generated first pass, about 2,400 reusable movements, and designers who finished each scene. Assassin's Creed Odyssey reached [about 30 hours of cinematic content](https://www.gdcvault.com/play/1026381/Procedural-Generation-of-Cinematic-Dialogues), with some generated part in every scene.

**A new pass never overwrites an edited key.** What a person changed belongs to them.

## The rule that prevents most cutscene bugs

> **What happens in the story is never an event on the timeline.** It is in `after`, and it is applied once, whether the scene was watched, skipped, or loaded in the middle.

Engines leave this open: in Godot [jumping ahead drops the events in between](https://raw.githubusercontent.com/godotengine/godot/master/doc/classes/AnimationPlayer.xml), Unity needs [a flag on each marker](https://docs.unity3d.com/Packages/com.unity.timeline@1.8/api/UnityEngine.Timeline.NotificationFlags.html), and Unreal [a setting per track](https://dev.epicgames.com/documentation/en-us/unreal-engine/what-happens-when-my-cinematic-ends-in-unreal-engine). That is how players skip a scene and never get the key.

CI plays every scene five ways: watched, skipped at the start, middle and end, and saved and loaded halfway. **The world must be the same each time.**

## A camera that knows film

[Rules of film were running in real time in 1996](https://www.microsoft.com/en-us/research/publication/the-virtual-cinematographer-a-paradigm-for-automatic-real-time-camera-control-and-directing/), as small state machines for "two people talk" or "someone walks". We keep that shape and call it a **style**.

| Rule | Checked by `ag scene check` |
|---|---|
| Stay on one side of the line between two people | Line crossed |
| Change size or angle enough between shots | Jump cut |
| Leave room where they look | Crowded frame |
| Nobody hides a face | Blocked view, tried again from another place |
| Nothing shorter than people can read | Shot too short, subtitle over a cut |
| Quiet lines come closer | Size follows mood |

A style is data: `calm`, `documentary`, `comic`, `one take`, `anime`. A package can add one. **Every rule can be broken on purpose, by saying so once.**

**One take without cuts** is a look, not a default. God of War's director said [the team doubted it for a long time](https://www.gamedeveloper.com/production/barlog-i-god-of-war-i-s-single-shot-camera-trick-was-a-tough-sell-for-devs).

## Timeline, for full control

Below the script is an ordinary timeline, as text: **scene, shot, track, key**.

| Track | Holds |
|---|---|
| Camera | Lens, path, focus, shake |
| People | Movement, face, eyes, props. **Roles, not fixed characters,** so your hero wears what they wear |
| Light and weather | Lights that exist only in this shot |
| Sound | Voice, effects, music with [bars](40-audio.md) |
| Time | Slow, stop |
| Text | Subtitles, titles |
| `describe` | Words for players who cannot see it |

- **Keys hang on lines, not seconds.** German takes longer than English, so each shot says whether it stretches, waits or stays.
- **In and out without a seam.** The scene starts from the pose and camera of that moment, and gives back a pose the player can continue from.
- **2D uses the same tracks** for sprites, layers and panels.

## No hitch at the cut

| Problem | Answer |
|---|---|
| The next room is not loaded | Each shot tells the [loader](57-smart-loading.md) its camera, seconds ahead |
| Old picture smears into the new one | One signal, `camera.cut`, clears every effect that remembers the last frame |
| First use of a shader | Recorded by a bot, compiled while loading |
| Scene looks worse than play, or better | Its own quality setting. It never changes the player's frame rate quietly |
| Still late | Hold the shot a moment longer, and write it to the log |

## Playing together

| Choice | Values |
|---|---|
| Who sees it | `me`, `party`, `everyone` |
| Who may skip | `each`, `vote`, `host`, `nobody` |

The server sends the scene's name, its start and the skip. Each client stages it alone, and the server applies `after`. [Blightbound keeps stories private and in motion](https://www.gamedeveloper.com/design/blightbound-s-approach-to-individual-storytelling-in-a-coop-game), so nobody waits: a good default for co-op.

## Video files

**Use video for what the engine cannot draw.** It is large, it ignores the player's choices, and it looks the same for ever. [Quantum Break streamed its episodes](https://gameinformer.com/b/news/archive/2016/03/01/quantum-break-live-action-scenes-streamed) to save space on disk.

| Part | Default | Why |
|---|---|---|
| Picture | **AV1**, 1080p at 30, or 720p on small phones | Small, and free of fees from the group that made it |
| Sound | Opus, one voice track per language and one shared track for the rest | Few files |
| Container | WebM | Simple |
| Decoder | The device's own when a test passes, else [dav1d](https://github.com/videolan/dav1d), BSD licence | The same result on Windows, Linux and Steam Deck |
| Browser | AV1 plus a second file | [Safari plays AV1 only with hardware for it](https://github.com/Fyrd/caniuse/blob/main/features-json/av1.json) |
| Tiny games | [pl_mpeg](https://github.com/phoboslab/pl_mpeg), one file, MIT | Old format, expired patents by its author's account |
| Paid option | Bink 2, through an adapter | On every console |

| Never by default | Because |
|---|---|
| Windows' Media Foundation | [Valve advises against it for Proton and Steam Deck](https://partner.steamgames.com/doc/steamhardware/proton) |
| A bundled H.264 or HEVC decoder | [Licence terms apply](https://www.via-la.com/licensing-programs/avc-h-264/). Use the system's |
| FFmpeg inside the game | [LGPL or GPL duties](https://www.ffmpeg.org/legal.html). Fine as a tool while cooking |

**AV1 is not free of doubt.** Its makers license it without fees, but others claim patents, and [one of them sued a large app in March 2026](https://accessadvance.com/2026/03/24/access-advance-licensor-sues-snap-inc-for-av1-and-hevc-patent-infringement/). We found no claim against a game, which is not proof of safety. The codec therefore stays behind a port, and one setting changes it.

**A video on a wall** (a television, a sign, a scoreboard) is decoded once, given smaller copies for distance, and stopped when nobody looks. Its sound goes on.

About 30 to 40 MB a minute at 1080p is our estimate for AV1, to be measured. The cooker prints the real number for each scene.

## For everyone

| Rule | Source |
|---|---|
| Subtitles on, or asked before the first scene. Name of the speaker, at most two lines of about 40 letters, size up to 200 % | [Xbox guideline 104](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/104) |
| **Pause at any time,** in videos too | [Xbox guideline 108](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/108) |
| Skip by holding, with a written record to read later | |
| A spoken description, where there is a gap | [Xbox guideline 111](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/111) |
| A warning before hard scenes, and a way around them | [Xbox guideline 123](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/123). `after` keeps the story whole |
| No more than three flashes a second over a large area | [ITU BT.1702](https://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.1702-3-202311-I!!PDF-E.pdf). Checked on videos and on staged scenes. We say "checked", never "safe" |

## Proof

| Check | Passes when |
|---|---|
| Script to scene | Ten lines of text become a staged scene in under 5 s, with no error from `ag scene check` |
| Five ways | Every sample scene leaves the same world, however it was watched |
| Languages | The same scene runs in the longest and shortest language with no cut-off line |
| Edits stay | A changed line restages the rest, and keeps every key a person moved |
| First frame | After a cut, no pixel depends on the shot before, and no frame is over budget |
| Video | One file plays on every listed device, from the same package |
| Without video | A game with no video contains no decoder |
