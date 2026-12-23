# Starpost · A calico sends a star home

[简体中文](README.zh-CN.md) · [10-second film with music](demo.mp4) · [Reference portrait](example.png)

![Pip catches a tiny star with a raised paw above the snowy harbour. The sky turns blue and the star opens into a crown.](preview.gif)

Look for two gold stitches on the scarf. Can you still find both when the sun turns into a crescent?

## Play the scene

Download [index.html](index.html) and open it in a modern browser. It runs offline. Tap the picture to pause, use the slider or its arrow keys to find the paw touch at frame 56, and tap **Sound** for the original score. Use **Replay** at the end. **Save PNG** captures a 960 × 960 frame. **Portrait PNG** gives Pip a plain backdrop.

## Try a character reference

This is an independent drawing exercise for [SnapRef Moss v4 Stable](https://huggingface.co/0ppxnhximxr/SnapRef-Moss-v4). Its author provides a reference adapter for MOSS-Image Base and a ComfyUI node. All art here is original Canvas code. The film and stills were rendered locally without running the adapter.

1. Start with [Pip](example.png) in **Character** mode if you have the upstream setup. The [paired prompts](prompts.md) change the light while holding the costume and framing steady. Keep the same seed for each pair.
2. Compare the two ears from the viewer's side, the mask seam and the scarf. Record which details drift. A nonhuman subject is an experiment. Similarity can vary.
3. For a ready-made layout test, use [Dusk](before.png) and [Night](after.png). In [Teruns Before & After](https://teruns.com/before-after-studio?utm_source=github&utm_medium=starpost&utm_campaign=before-after-studio&utm_content=before-after-studio), choose the images in order, select **Side by side**, expand **Adjust individual images**, tick **Show whole image** and save a 16:9 PNG. The 1920 × 1080 result shows both full frames. Teruns handles the layout. The cat and the soundtrack live in the HTML.

The MIT license covers the original files here. Model weights, software dependencies and rights to any other inputs are separate.
