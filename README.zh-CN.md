# 星星邮差

[English](README.md) · [十秒有声短片](demo.mp4) · [花猫参考图](example.png)

![雪夜港口屋顶上的花猫抬爪送出一颗星](preview.gif)

留意围巾末端两道金线。太阳变成弯月后，还能找到它们吗？

下载 [index.html](index.html) 后在浏览器打开，离线即可运行。点画面暂停，拖进度条或用方向键找到第 56 帧，观察爪尖与星星。点 Sound 打开原创配乐。Dusk 和 Night 跳到黄昏和夜景，Save PNG 保存 960 × 960 当前帧，Portrait PNG 导出干净背景的花猫。

[SnapRef Moss v4 Stable](https://huggingface.co/0ppxnhximxr/SnapRef-Moss-v4) 是独立作者开发的 MOSS-Image Base 参考图适配器。已有上游环境时，可用 Character 模式加载 [参考图](example.png)，固定种子，试用[两组提示](prompts.md)。留意耳朵左右、面部分色和围巾金线。动物角色的保持效果需要实测。

使用自绘[黄昏](before.png)与[夜景](after.png)练习排版。进入 [Teruns 双图对比](https://teruns.com/before-after-studio?utm_source=github&utm_medium=starpost&utm_campaign=before-after-studio&utm_content=before-after-studio)，依次选图，选择 Side by side，展开 Adjust individual images，勾选 Show whole image，按 16:9 保存 PNG，得到 1920 × 1080 对照图。主站负责排版，动画和配乐在本地网页中运行。

全部成片和图片由本地代码绘制，未运行适配器。MIT 仅适用于本仓库原创文件。上游软件、模型权重和外部输入各自适用原许可。
