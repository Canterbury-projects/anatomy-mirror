# Anatomy Mirror

See inside your own body. Anatomy Mirror uses a webcam and live body tracking to overlay a real skeleton, muscles and organs on whoever stands in front of the camera. When you move, the anatomy moves with you.

**Try it:** https://canterbury-projects.github.io/anatomy-mirror/

It was built for a Year 9 Science classroom and works best on a big screen or projector with a webcam.

## What it does

| View | What students see |
|---|---|
| Skeleton | Every bone, from the skull to the toes, fitted to each body segment and labelled |
| Muscles | The main muscle groups. Bend your elbow and the biceps shortens and bulges |
| Organs | Brain, heart, lungs, liver, stomach, intestines, kidneys and bladder |
| Joints | Ball and socket, hinge, pivot and gliding joints, with live elbow and knee angles |
| Touch it quiz | The anatomy is hidden. Students touch the body part named on screen |

Up to two people can be tracked at once. The camera image can be shown bright, faded, as an X-ray or turned off, and labels can be switched on or off. **Demo without camera** shows an animated figure so you can preview everything without a webcam.

## How to use it

1. Open the link above in **Chrome or Edge** on a computer with a webcam.
2. Click **Start camera** and allow camera access.
3. Stand 2 to 3 metres from the camera, facing it, so it can see you from head to knees (head to feet is better).
4. The first load can take up to 20 seconds while the tracking model downloads.

You can also download `index.html` and open it from your computer. If you do, open it from a local folder such as Downloads or the Desktop: browsers often block the camera for files opened from OneDrive, SharePoint or network drives.

**Internet access is still needed**, because the body-tracking model loads from the internet. If it doesn't start at school, ask IT to allow these two sites through the web filter:

- `cdn.jsdelivr.net`
- `storage.googleapis.com`

## Privacy

The video is processed in the browser on your own computer. **No images or video are recorded, stored or uploaded anywhere.** The only things downloaded are the page itself and the tracking model.

## Limitations

- The anatomy is placed from the camera's estimate of where your joints are, so expect small offsets, especially when standing side-on.
- The images are front-view illustrations. Turning sideways does not show a side view.
- The BodyParts3D data has no lung or face-muscle models. The lungs are drawn around the real airway tree, and the face shows bone.

## Credits and licences

- **Code:** © 2026 James Jenkins, released under the [MIT licence](LICENSE). Use it, change it and share it however you like, as long as the copyright notice stays.
- **Anatomy images:** rendered from [BodyParts3D](https://dbarchive.biosciencedbc.jp/en/bodyparts3d/), © The Database Center for Life Science licensed under [CC Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). If you reuse or change the images, keep this credit.
- **Body tracking:** [Google MediaPipe](https://github.com/google-ai-edge/mediapipe), Apache License 2.0, loaded at run time.

## Changing it

Everything is in one file, `index.html`:

- The anatomy images, their joint anchor points, the labels and the quiz targets are in the `DATA` object at the top of the first script.
- The text for each view is in `MODE_INFO`.
- Each view is drawn by a short function: `drawSkeleton`, `drawMusclesReal`, `drawOrgansLayer` and `drawJoints`.

---

Made with Claude by James Jenkins, Science teacher at Canterbury College. For more classroom tools, see [5thperiodscience.org](https://5thperiodscience.org).
