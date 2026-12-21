# Kurisu 08 · Undertone

[All downloads](README.md#downloads) · [Try the demo](https://linaqruf.github.io/kurisu-04/) · [Sharing terms](SHARING-08.md)

![The brown jacket, open lab coat and buttoned lab coat in full view.](assets/Kurisu-08-Outfits.jpg)

## Start in VTube Studio

1. Extract the ZIP and open **Live2DModels**. If you have a previous copy, back up the whole outfit folder, including your tracking settings, outside the app first.
2. Copy the **Kurisu-08-Classic**, **Kurisu-08-Open** or **Kurisu-08-Buttoned** folder into [VTube Studio’s Live2DModels folder](https://github.com/DenchiSoft/VTubeStudio/wiki/Loading-your-own-Models). You can install all three. Use the complete new folders so the model and its settings match.
3. Choose an outfit in the model picker. Kurisu starts in full view. For a portrait, unlock her with the yellow padlock if needed, scroll up over her to zoom in and drag to frame her face. Scroll down to zoom out. When you’re ready to track, face forward and calibrate with a relaxed expression.

If a previous close-up returns at startup, select the model again from the picker or zoom out. If she is missing from the list, check the folder depth and restart the app.

For example, the Classic model should be at `Live2DModels/Kurisu-08-Classic/Kurisu-08-Classic.model3.json`. The three outfits load as separate models. The instant outfit switch and the lab are part of the browser demo.

## Compare the models

Use **04**, **08** or **Compare** in the top left of the lab. In Compare the original 04 is on the left. On the right, switch 08 between the jacket and both lab coats. Both rigs share one motion clock, gaze and camera scale. Each uses its own physics. Only 08 has independent blush.

Try **G → Kurisu 04 → Hey. Up here.** Press **P** to pause on her first line, **W** to change the 08 outfit, then **P** to resume. The 04 and 08 tabs inside the motion list choose the performance. The picker above the stage chooses the model.

**Download model** opens the selected version’s GitHub release. Compare opens 08. The archive for 04 still has its original 26 motions. The shared browser player lets you try the newer performances on 04 too.

## Eight screen buttons

| Button | Performance |
| ---: | --- |
| 1 | Second Take |
| 2 | Really? |
| 3 | Cute both days? |
| 4 | Enough. |
| 5 | I’m listening |
| 6 | There you are |
| 7 | I meant you |
| 8 | You blinked! |

Start with **2**, let her look back, then try **3**. The blush comes in just after the glance. Try **4** for a sharper objection.

Button 1 plays the 14-second *Second Take*. For the closest match, pause live tracking and automatic blinking and clear expression toggles. Buttons 2–8 are short, silent reactions. They leave mouth opening, vowels, breathing and physics free. Turn tracking back on to speak.

### In the browser

Use **1–8** in [Promised Rinascimento](https://linaqruf.github.io/kurisu-04/) or open **34 motions → Kurisu 08**. All eight performances show English captions with the original mouth animation. **1** plays the short *Second Take* with its four lines. **2–8** play the matching moments from *A Little to the Left*. Choose **Film retake** for the full exchange at the end of that film. Both films use on-screen dialogue without recorded voices.

## Play the 04 motions

Each outfit includes **34 motions**. You get all 26 files from Kurisu 04 and eight performances from 08. Both versions share the same looping `Breathe` idle.

In [Promised Rinascimento](https://linaqruf.github.io/kurisu-04/), choose **34 motions** (**G**) and select **Kurisu 04** or **Kurisu 08**. Tap the title to return to the list. Use **←** and **→** to step through all 34 or **R** to replay. **Outfits** (**W**) holds the current pose while you choose. Changing outfits after a motion ends replays it. Press **Esc** or use the player’s × to return to the lab.

Every selection has on-screen English dialogue. The 22 previously silent motions have new lines and lip movements just for the browser. Select **Breathe** for one line before she settles into a quiet loop. The demo has no voice audio.

Try the heel lift from *One More Take* in a lab coat. In [VTube Studio’s hotkey settings](https://github.com/DenchiSoft/VTubeStudio/wiki/VTS-Model-Settings#hotkey-settings-and-types), add a **Play Animation** hotkey for `OnePhoto.motion3.json`. Enable keyboard hotkeys and choose a free key, or reassign one of the eight screen buttons. Each outfit keeps its own bindings. Keyboard hotkeys start off.

| Look for | Files in the outfit’s `animations` folder, without `.motion3.json` |
| --- | --- |
| *One More Take*, in order | `UpHere`, `OnePhoto`, `NotReady`, `InThePicture` |
| Gestures | `hello`, `nod`, `nod2`, `tilt`, `tilt2`, `shake` |
| Quick reactions | `notice`, `oh`, `startle`, `startle2`, `wink`, `giggle`, `shy`, `sigh` |
| Longer reactions | `Brighten`, `Flustered`, `Pleased` |
| Posture | `Settle`, `Aside`, `Consider`, `Lean` |

The film clips include a full performance. Pause tracking and automatic blinking if you want to see the original timing. The 04 clips leave the new blush control alone. Clear any active expression presets before comparing takes.

## Expressions and blush

Try one expression at a time. The four new faces are **Listening**, **Really?**, **Enough.** and **Quiet relief**. You can pair them with one of **Blush Clear**, **Blush Soft** or **Blush Warm**. Assign expression shortcuts in VTube Studio if you want them. The eight screen buttons play motions.

Each model has 67 parameters, 15 physics groups at 30 Hz, 47 tracking mappings and a single 8192 × 8192 texture. The idle drives breathing. On devices with limited graphics memory, try the web demo first.

We tested all eight buttons on each outfit in VTube Studio 1.35.10 on Windows. Live camera and microphone tracking are still untested.

## Edit the artwork

Download the editable ZIP for your outfit. Keep the PSD beside its matching Cubism project. Open the .cmo3 file for the fitted model. If prompted to relink, select the neighboring PSD. Read START-HERE.md in the ZIP before reimporting.

Classic and Open have 282 paint layers each. Buttoned has 280. The full 4160 × 9800 PSD preserves the paint stack. The fitted hem of the closed coat depends on mesh placement and draw order. On the open coat, the bottom row of the torso deformer keeps the waist and sleeve edges aligned during turns.

Use **ParamBlush** for overall cheek color. It scales six cheek meshes. **ParamCheek** adds a flush within that limit. Expression and motion files travel with the VTube Studio download.

Unofficial STEINS;GATE fan model by @linaqruf_ × Astra. See [sharing terms](SHARING-08.md).
