# Editing Kurisu 04

[Back to Kurisu 04](KURISU-04.md) · [Sharing terms](LICENSE.md)

## Choose the file to change

| Task | Starting point |
| --- | --- |
| Repaint a strand or sleeve | `Kurisu04.psd` from the editable ZIP |
| Adjust deformations, draw order or physics | `Kurisu04.cmo3` from the editable ZIP |
| Inspect exported texture, masks and motion groups | [Model definition](model/Kurisu04/Kurisu04.model3.json) and [runtime files](model/Kurisu04) |
| Change tracking inputs or on-screen buttons | [VTube Studio profile](model/Kurisu04/Kurisu04.vtube.json) |
| Compare motion curves and facial targets | [Motions](model/Kurisu04/animations) · [Expressions](model/Kurisu04/expressions) · [Physics](model/Kurisu04/Kurisu04.physics3.json) |

## A first edit

1. Extract `Kurisu-04-Editable.zip`. Duplicate the extracted folder so you have a clean reference.
2. Open `Kurisu04.cmo3` in Cubism Editor. Keep `Kurisu04.psd` beside it. If Cubism asks for a source drawing, select that file.
3. Move `ParamAngleX` slowly in both directions. Watch the hair cover the ears, then return to zero. Try taking `ParamEyeROpen` to zero. For a closed smile, take both eye-open values to 0 and both eye-smile values to 1.
4. When editing the PSD, preserve layer and group names for parts you want Cubism to recognize. The 36 hidden layers are intentional alternates. Hair, cuffs and other pieces include paint behind adjacent parts. Cubism applies the final masks. To refresh the drawing on a copy, drag the PSD into Cubism, choose the open Kurisu 04 model and select **Replace [ Kurisu04.psd ]**. Adding every layer as a new ArtMesh duplicates the artwork.
5. In physics preview, turn and stop. Check the fringe, long hair and tie as they settle. Shift `ParamWeight` and bend one knee at a time to check the waist and planted feet.

## Export and test a copy

Export into a new folder. Preserve the original model and your local tracking settings. Keep the texture directory and the relative paths in the model JSON together. If you replace the model JSON, check its motion and expression references against the included definition. Export the physics too.

Tap the top circle to play [Hey. Up here.](model/Kurisu04/animations/UpHere.motion3.json). Watch for a clean return to tracking. The [second](model/Kurisu04/animations/OnePhoto.motion3.json), [seventh](model/Kurisu04/animations/NotReady.motion3.json) and [eighth](model/Kurisu04/animations/InThePicture.motion3.json) circles use the other film clips. Each one has a short lead-in and release. All four leave the 15 physics outputs to the live solver.

To customize the layout, change an existing animation assignment. The profile points to the animation filename, while the model definition uses its path relative to the model folder. Keep the screen button numbers unique and within 1–8.

## Verify a download

Download `SHA256SUMS.txt` beside your ZIP. From that folder in PowerShell, run the line for the file you chose and compare the resulting hash with the matching line in the checksum file.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath .\Kurisu-04-VTube-Studio.zip).Hash.ToLowerInvariant()
(Get-FileHash -Algorithm SHA256 -LiteralPath .\Kurisu-04-Editable.zip).Hash.ToLowerInvariant()
```

## Tested versions and limits

- We opened the extracted project in Cubism Editor 5.3.05. We checked turns, eye closure and physics, replaced the PSD in a test copy, checked the turn again and saved the copy. The included runtime targets SDK 5.0. The release copy uses the relative filename `Kurisu04.psd` for both the drawing name and file reference. All 1,404 embedded resources matched the original.
- The full PSD was checked against 280 painted layers. All 280 layer names match the exported ArtMesh IDs.
- We extracted the ZIPs into clean folders and evaluated the VTube Studio model in Cubism Core 6.0.1. The 26 clips covered 3,928 sampled frames. We also tested 10 expressions at three horizontal angles. No triangles flipped in these samples.
- We loaded the extracted model in VTube Studio 1.35.10 on Windows and played all eight on-screen buttons. We didn’t test webcam or microphone calibration on a second machine.
