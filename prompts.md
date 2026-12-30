# Direct a synchronized race · 四窗导演练习

Use these briefs to storyboard or change the local code. The [Multics student](https://github.com/TencentARC/Multics) needs its own control data and weights. These descriptions alone cannot drive it. The browser demo reads no text prompts.

## One moment, four subjects

> Draw a moonlit port as a richly printed travel poster. Set a red dirigible with a brass compass star against blue mountains. Below it, give the teal racing boat a red pennant and a single dark 7. Place a white lighthouse with red stripes at the midpoint. Its lantern sweeps across the slate roofs and the water carries a broken ribbon of light. Hold the silhouettes apart. Keep the horizon still.

> 四个画面同时走时。左上港湾全景保留灯塔、船和飞艇。右上跟随飞艇的金色舷窗，左下追踪七号船的青绿色帆，右下紧贴灯室，让鸟群掠过光束。全景里的灯扫向左侧时，灯室近景也要扫向左侧。全程只出现同一艘船、同一艘飞艇和同一座灯塔。

## A test you can repeat

1. **0–2.1 s** — Open on the whole race. Let the harbor shrink toward the upper left while the close views appear underneath.
2. **2.1–6.48 s** — Keep the race visible in all four panes through shared cues. At about four seconds the gold nose reaches the centerline. The bow follows just under a second later. Watch the trailing flag and gulls move independently.
3. **6.48–12 s** — Expand to the harbor. Sweep fireworks over the sailboat's wake. Let the boat pull ahead. Hold a clear strip of water between the racers and the bottom edge.

**Change the winner.** In the local HTML, locate the boat position in the function named renderWorld. Replace `B=128+t*86` with `B=128+t*65`. Reload, pause at 11.92 s and compare the bow and nose. The water crop follows the slower boat without a second timing edit. To restore the original, put 86 back.

**改写结局。** 把船的横向速度从每秒 86 改为 65，其他参数保持不变。保存并重新打开网页，在 11.92 秒看船头是否仍领先。用同一全景分别保存两版，比较只改一个速度参数怎样改变结果。改动只影响网页绘制，已录好的短片保持原样。
