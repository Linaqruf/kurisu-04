# Kurisu 08 · Setup and controls

[All downloads](README.md#downloads) · [Try the demo](https://linaqruf.github.io/kurisu-04/) · [Sharing terms](SHARING-08.md)

Choose [Holly in Merlot](https://github.com/Linaqruf/kurisu-04/releases/tag/kurisu-08-v1.1.0) for the Christmas coat or [Undertone](https://github.com/Linaqruf/kurisu-04/releases/tag/kurisu-08-v1.0.0) for the three outfits below. You can install either pack on its own.

![The brown jacket, open lab coat and buttoned lab coat in full view.](assets/Kurisu-08-Outfits.jpg)

## Start in VTube Studio

1. Extract the ZIP and open **Live2DModels**. If you have a previous copy, back up the whole outfit folder, including your tracking settings, outside the app first.
2. Copy **Kurisu-08-Holly**, **Kurisu-08-Classic**, **Kurisu-08-Open** or **Kurisu-08-Buttoned** into [VTube Studio’s Live2DModels folder](https://github.com/DenchiSoft/VTubeStudio/wiki/Loading-your-own-Models). You can install all four. Copy each complete folder so the model and its settings match.
3. Choose an outfit in the model picker. Kurisu starts in full view. For a portrait, unlock her with the yellow padlock if needed, scroll up over her to zoom in and drag to frame her face. Scroll down to zoom out. When you’re ready to track, face forward and calibrate with a relaxed expression.

If a previous close-up returns at startup, select the model again from the picker or zoom out. If she is missing from the list, check the folder depth and restart the app.

For example, Holly should be at `Live2DModels/Kurisu-08-Holly/Kurisu-08-Holly.model3.json`. The four outfits load as separate models. The instant outfit switch and the lab are part of the browser demo.

## Compare the models

Use **04**, **08** or **Compare** in the top left of the lab. In Compare the original 04 is on the left. On the right, switch 08 between the jacket, both lab coats and [Holly](https://linaqruf.github.io/kurisu-04/?outfit=holly). Both rigs share one motion clock, gaze and camera scale. Each uses its own physics. Only 08 has independent blush.

Try **G → Kurisu 04 → Hey. Up here.** Press **P** to pause on her first line, **W** to change the 08 outfit, then **P** to resume. The 04 and 08 tabs inside the motion list choose the performance. The picker above the stage chooses the model.

**Download model** opens the release for the selected outfit. In Compare it follows the 08 outfit. The archive for 04 still has its original 26 motions. The shared browser player lets you try the newer performances on 04 too.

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

All four outfits have 47 tracking mappings and a breathing idle. The original trio each use 67 parameters, 15 physics groups and one 8192 × 8192 texture. Holly adds a moving pom-pom for 68 parameters, 16 physics groups and two 8192 × 8192 textures. On devices with limited graphics memory, try the web demo first.

We tested all eight buttons on the original three outfits in VTube Studio 1.35.10 on Windows. We tested Holly in VTube Studio before adjusting her shoulder seams. We checked the revised outfit in Cubism and the web player. Live camera and microphone tracking are still untested.

## Edit the artwork

Download the editable ZIP for your outfit. Open the .cmo3 file for the fitted model. Read START-HERE.md before reimporting.

**Holly in Merlot** ships with a self-contained Cubism project. **Skip relinking** if the editor asks for the old Buttoned PSD. Holly’s 4160 × 10350 PSD is a separate painting. Reimporting it over the fitted model can break the rig. Work in a copy and fit any new artwork individually. Try the **Holly shoulder blend** deformer and **ParamHollySwing** to explore the coat and pom-pom.

**Classic, Open and Buttoned** each come with a matching PSD. Keep it beside its Cubism project and select it if the editor asks you to relink.

Classic and Open have 282 paint layers each. Buttoned has 280. The full 4160 × 9800 PSD preserves the paint stack. The fitted hem of the closed coat depends on mesh placement and draw order. On the open coat, the bottom row of the torso deformer keeps the waist and sleeve edges aligned during turns.

Use **ParamBlush** for overall cheek color. It scales six cheek meshes. **ParamCheek** adds a flush within that limit. Expression and motion files travel with the VTube Studio download.

Unofficial STEINS;GATE fan model by @linaqruf_ × Astra. See [sharing terms](SHARING-08.md).
