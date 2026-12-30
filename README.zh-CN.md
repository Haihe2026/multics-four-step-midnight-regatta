# 午夜帆赛

七号帆船能追上红色飞艇吗？

![月光港湾上，飞艇和帆船从灯塔前经过，四个画面同步切换，烟花在水面上空绽开。](preview.gif)

[看 12 秒无声短片](demo.mp4) · [English](README.md) · [分镜与提示词](prompts.md)

[下载整个项目](https://github.com/Haihe2026/multics-four-step-midnight-regatta/archive/refs/heads/main.zip)，解压后用浏览器打开 **index.html**。也可只保存[单个网页](https://raw.githubusercontent.com/Haihe2026/multics-four-step-midnight-regatta/main/index.html)。离线可用，无需注册或安装依赖。

## 找到越线的一刻

在 4.00 秒暂停，点 **Four up**。把左上角灯塔中心当作途中检查线，观察飞艇鼻尖。选中时间条，按左右方向键微调，找出七号船船头越线的时刻。再看烟花升起后，谁跑到了前面。

- **Film** 从全景展开成四窗，再拉回全景。
- **Four up** 左上看全港，右上看飞艇，左下跟船，右下看灯室与飞鸟。
- **Harbor、Airship、Water、Beacon** 可单独放大，切换时共用同一时钟。
- **Before** 和 **Fireworks** 分别停在全景 0.40 秒和 11.92 秒。用 **Save frame** 保存当前画面为 1280 × 720 PNG。

## 为什么做四窗

腾讯 ARC 为 [Multics](https://github.com/TencentARC/Multics) 发布了[四步蒸馏学生适配器](https://huggingface.co/TencentARC/Multics/blob/main/multics/4players/distill/step001000/README.md)。官方示例依赖基础权重、预录控制与分组信息，[推理说明](https://github.com/TencentARC/Multics/blob/main/docs/REALTIME.md)列出了硬件与计时条件。

这部短片用 Canvas 自绘，四窗裁自同一幅随时间变化的二维图景，方便练习同步、构图和遮挡。画面没有独立的三维机位，不运行模型，也不代表模型实测效果或速度。项目未包含权重、外部影片或在线脚本。

## 做一张比赛前后对照图

把[出发](before.png)和[庆祝](after.png)存到本机，在 [Teruns 双图工具](https://teruns.com/before-after-studio?utm_source=github&utm_medium=midnight_regatta&utm_campaign=before-after-studio) 依次选入。点 **Side by side**，展开 **Adjust individual images** 并勾选完整显示，导出 PNG。四窗跟随和烟花动画在本项目网页中运行。

[更多动效练习](https://github.com/Haihe2026/awesome-ai-motion-examples) · [项目 MIT 许可](LICENSE)
