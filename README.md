# Midnight Regatta
### Can a sailboat catch an airship?

![A red airship races a turquoise sailboat across a moonlit harbor. Four views track the same finish.](preview.gif)

[Watch the 12-second film](demo.mp4) · [中文](README.zh-CN.md) · [Direct the shots](prompts.md)

Download [the single HTML file](https://raw.githubusercontent.com/Haihe2026/multics-four-step-midnight-regatta/main/index.html) and open the saved file in a browser. You can also [get the ZIP](https://github.com/Haihe2026/multics-four-step-midnight-regatta/archive/refs/heads/main.zip), unzip and open **index.html**. No server, install or account required. The film is silent.

**Freeze the race.** Pause at 4.00 s and choose **Four up**. Look for the airship nose relative to the center of the beacon in the upper left. Then step forward with the arrow keys on the time slider. When does the boat's bow pass that same line? Now follow the red flag to see who leads at the end.

| View | What to look for |
|---|---|
| Film | A wide shot opens into four views, then returns for the fireworks. |
| Four up | Harbor and airship above, sailboat and beacon below. |
| Harbor | Use the lighthouse as the halfway checkpoint. |
| Airship | The gondola propeller turns below a ribbed red envelope. |
| Water | A wake follows the number 7 sail. |
| Beacon | Gulls pass the rotating light. |

All views read a single time in seconds. Click a view at any time to switch without restarting. **Before** and **Fireworks** pause the harbor at 0.40 and 11.92 seconds. **Save frame** writes the current view as a 1280 × 720 PNG.

## A synchronized-view exercise for Multics

Tencent ARC released a [four-step student adapter](https://huggingface.co/TencentARC/Multics/blob/main/multics/4players/distill/step001000/README.md) for [Multics](https://github.com/TencentARC/Multics). Its examples use recorded player controls, group membership and a shared timeline. See the [inference notes](https://github.com/TencentARC/Multics/blob/main/docs/REALTIME.md) for hardware and timing conditions.

Here, every graphic is drawn locally with Canvas. Four crops of one illustrated scene let you test timing, framing and occlusion. They share a flat viewpoint. The example does not simulate four independent 3D cameras, run the model or measure inference speed. The film and stills are original Teruns renders. No model weights, third-party footage or remote scripts are bundled.

## Make a two-frame study

Save the [start](before.png) and [celebration](after.png). Load both into [Teruns Before & After](https://teruns.com/before-after-studio?utm_source=github&utm_medium=midnight_regatta&utm_campaign=before-after-studio), choose **Side by side**, open **Adjust individual images** and fit both images inside the frame. Export a comparison PNG. The browser file here handles the animation and four-view timing.

[Explore more motion exercises](https://github.com/Haihe2026/awesome-ai-motion-examples) · [MIT license for this project](LICENSE)
