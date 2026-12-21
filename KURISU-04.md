# Kurisu 04

A free, full-body **Makise Kurisu** fan model for **VTube Studio** and **Live2D Cubism**. This is the brown-jacket model from [*One More Take*](https://youtu.be/epWNNOHI7Gw).

[**Try the live demo**](https://linaqruf.github.io/kurisu-04/04.html) · [**Download v1.0.0**](https://github.com/Linaqruf/kurisu-04/releases/tag/v1.0.0) · [Controls](#controls) · [Edit the rig](EDITING.md) · [Sharing terms](LICENSE.md)

![Kurisu in her brown jacket beside close-ups of four expressions. From top left, pleased, thinking, flustered and winking.](assets/Kurisu-04.jpg)

## Downloads

Pick the ZIP for your app. Each works on its own.

| I want to… | File | Size |
| --- | --- | ---: |
| Try face tracking or play the animations | [VTube Studio model](https://github.com/Linaqruf/kurisu-04/releases/download/v1.0.0/Kurisu-04-VTube-Studio.zip) | 13.6 MiB |
| Edit the drawing and the rig | [Cubism project and layered PSD](https://github.com/Linaqruf/kurisu-04/releases/download/v1.0.0/Kurisu-04-Editable.zip) | 97.4 MiB |

The [model folder](model/Kurisu04) in this repository also works directly in VTube Studio. GitHub’s automatic **Source code** archives include that folder. The PSD and Cubism project are in the **Editable** release ZIP only.

[Check the SHA-256 hashes](https://github.com/Linaqruf/kurisu-04/releases/download/v1.0.0/SHA256SUMS.txt) · [Installation and editing notes](EDITING.md)

## Promised Rinascimento

[Open the Live2D model demo](https://linaqruf.github.io/kurisu-04/04.html) in a browser with WebGL 2. Move slowly to see her follow you. Start on her hair and keep dragging for a head pat. Tap the title to switch on the fan and watch the ends of her hair.

**Try expressions** previews four reactions and includes a wink test and a photo tool. **Film moments** plays the other four buttons. Press **C** for the full figure, **1–8** to preview the motions or **?** for help.

The demo uses the same model, texture and physics as the download. The lab, touch controls, scripted captions and photos run in the browser. No AI service, sign-in, camera or microphone is involved. The ZIPs contain the model and its files. The demo stays on the web.

## Start in VTube Studio

1. Extract the VTube Studio ZIP. Find the **`Kurisu04`** folder that contains `Kurisu04.model3.json`.
2. Copy that folder into [VTube Studio’s Live2DModels folder](https://github.com/DenchiSoft/VTubeStudio/wiki/Loading-your-own-Models). Back up any earlier copy first.
3. Select **Kurisu 04**. Tap the **top circle on the right** for the opening of *One More Take*. Try the fourth circle for a wink.

If she doesn’t appear, check the folder depth. The path should end in `Live2DModels/Kurisu04/Kurisu04.model3.json`. Restart VTube Studio if needed.

## Controls

Count the circles on the right **from top to bottom**. Keyboard shortcuts are off by default.

![The eight buttons in order, with a pose from each clip, its duration and the film timestamps for buttons 1, 2, 7 and 8.](assets/Controls.jpg)

| Circle | Motion | What to watch for |
| ---: | --- | --- |
| 1 | [Hey. Up here.](https://youtu.be/epWNNOHI7Gw?t=0) | She catches your eye and tilts her head. |
| 2 | [Just one photo](https://youtu.be/epWNNOHI7Gw?t=12) | Zoom out to see the weight shift and heel lift. |
| 3 | Flustered | She turns away with a blush. |
| 4 | Wink | A quick one-eye smile. |
| 5 | Giggle | Her shoulders bounce. |
| 6 | Pleased | A softer smile and a lingering head tilt. |
| 7 | [I wasn’t ready!](https://youtu.be/epWNNOHI7Gw?t=88) | The shutter catches her mid-laugh. |
| 8 | [Get in the picture](https://youtu.be/epWNNOHI7Gw?t=99) | She leans in and closes her eyes for the last smile. |

The four linked motions use Kurisu’s performance data from *One More Take*. They play silently. Leave physics on for the follow-through in her hair and tie. To try another [motion](model/Kurisu04/animations), reassign one of the eight circles in a copy of the profile.

For tracking, calibrate facing forward with a relaxed expression. Let a performance finish before checking live blinks or speech. Voice tracking uses your own mic and lip sync settings.

Kurisu is rigged for standing, shifting her weight and moderate turns. She can move her wrists, knees and heels. The film’s lab, music and camera movements are separate.

## Inside the model

| Component | Details |
| --- | --- |
| Layered artwork | 4160 × 9800 px, 280 painted layers, 73 groups |
| Rig | 280 ArtMeshes, 66 parameters, 15 physics groups at 30 fps |
| VTube Studio | One 4096 × 4096 texture, 47 tracking mappings and 8 on-screen buttons |
| Performance | [26 motions](model/Kurisu04/animations) and [10 expressions](model/Kurisu04/expressions) |

To start editing, extract the editable ZIP and open **`Kurisu04.cmo3`** beside **`Kurisu04.psd`**. See [Editing and testing](EDITING.md) for the layer structure, expressions, physics, verification and tested versions.

## One More Take

[![Watch One More Take on YouTube. Kurisu waits beside the lab window in Akihabara.](assets/One-More-Take.jpg)](https://youtu.be/epWNNOHI7Gw)

[Watch the film](https://youtu.be/epWNNOHI7Gw) · 1 min 48 s · English dialogue on screen

**Why 04?** I named the file *Kurisu 04* because this was the fourth iteration of our Live2D model. Only later did I realize she was [Lab Member No. 004](https://steinsgate.jp/15th/live/) all along. I wish I could say we planned that. ❤️

## Credits and sharing

Made by [Linaqruf](https://x.com/linaqruf_) with Astra (OpenAI Codex). We used NovelAI illustrations as references. Astra helped redraw the parts, build the Live2D rig and test the motion. The film’s instrumental, *One Second Early*, was generated with Suno v6.1.

You can use and edit this model for free, and **share edits for free with credit to @linaqruf_**. No resale. See the [sharing terms](LICENSE.md).

Unofficial STEINS;GATE fan work. The original character and series belong to their respective rights holders.

[Release history](CHANGELOG.md) · [Report an issue or contribute](CONTRIBUTING.md)
