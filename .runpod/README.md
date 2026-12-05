![Z-Image Turbo for ComfyUI](https://raw.githubusercontent.com/acdevmedia/comfy-zimage/develop/docs/banner.png)

**Fast, photoreal images from a sentence, in 8 steps.** This listing runs Tongyi-MAI's Z-Image Turbo (and the 25-step base model) in ComfyUI. Everything installs itself: no terminal, no downloads by hand.

> **New to Runpod?** A *Pod* is a GPU computer you rent by the hour. This Hub listing sets it up for you. You pay while it runs, so **Terminate** it when you're done.

**No account needed.** The model is free and ungated.

## Start in 4 steps

1. Click **Deploy**, pick the **Pod** option, choose a **48 GB** GPU (L40S, A40 or RTX A6000) and keep the **200 GB** disk.
2. Open the Pod's **Logs**. The first start downloads about **21 GB** of models.
3. Wait until the logs say ComfyUI is ready.
4. Click **Connect → HTTP 8000 (ComfyUI)**.

## Make your first image

| Workflow | Use it for |
|---|---|
| **01 Turbo Text to Image** ⭐ | fast images in 8 steps, start here |
| 02 Turbo Image to Image | a variation of a picture you upload |
| 03 / 04 Base Text / Image to Image | the 25-step model (set `MODEL_MODE=base` or `both`) |

1. Open **Workflows** (left sidebar) and pick **01**.
2. Replace the prompt with your own and click **Run**.

The canvas is 1280 × 720 by default. The seed changes every run; fix it to repeat an image. Recent images appear in a strip along the bottom. Click one to view it, press **space** to pick it and **D** to download.

**Image to image** makes a *variation*: describe the picture you want, not the change. Lower **denoise** (default 0.6) to stay closer to your photo. For precise edits, use the Qwen Image Edit template.

## Save your images

- Right-click a result and choose **Save Image**, or use **Download picked** in the bottom strip.
- **The disk is temporary.** Download what you want to keep before you stop or terminate the Pod.

## Tips

- **Faster downloads:** add a Hugging Face **Read** token as the Runpod secret `HUGGINGFACE_TOKEN`. It's optional.
- **Connect shows 403?** Open `https://<your-pod-id>-8000.proxy.runpod.net` in a new tab.

## Serverless (advanced)

You can also deploy this listing as a **Serverless** load-balancer endpoint instead of a Pod. Set minimum and maximum workers to **1** so uploads and the queue stay on one worker, and send your Runpod API key in the `Authorization` header. For use in a browser, a Pod is much simpler.

📖 **Full guide** (variants, LoRAs, settings): [github.com/acdevmedia/comfy-zimage](https://github.com/acdevmedia/comfy-zimage)
