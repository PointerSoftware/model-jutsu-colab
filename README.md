# Model Jutsu on Colab and RunningHub

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PointerSoftware/model-jutsu-colab/blob/main/Model%20Jutsu%20Colab.ipynb)

Choose how to run a MiniMax H3 character swap.

- **[Google Colab](#run-in-colab)** runs the Model Jutsu workflow with automatic shot planning, Prompt Maker, and a persistent Google Drive cache.
- **[RunningHub](#run-in-runninghub)** imports a ComfyUI graph for swapping one person in a continuous shot. It uses native MiniMax H3 nodes and VideoHelperSuite.

## Run in Colab

The Colab workspace supports video and reference-photo uploads, light and dark themes, a separate browser tab, and MP4 exports.

1. Click **Open in Colab** above. You can also download the [notebook](Model%20Jutsu%20Colab.ipynb) from GitHub and upload it in Colab.
2. Select an NVIDIA GPU runtime and run **Launch Model Jutsu**. Authorize Google Drive when prompted.
3. Upload a source video and character photos, describe the swap, and click **Queue render**.
4. Run **Render queued video** in the notebook and keep the notebook open while the cell runs. The workspace shows the same stage, elapsed time, render piece, and sampling progress.

ComfyUI loads weights directly from Drive and downloads missing weights to the same folder. The complete set takes about 60 GB of Google Drive space. A high-memory GPU runtime is recommended. For a quick check, try **480p · Draft** at a short duration.

The swap estimate appears once ComfyUI has enough timing data. It covers character-swap generation, with separate status for prompt preparation, face refinement, and export. A running notebook cell gives Colab an active render to track. Colab's limits on session length and compute units still apply. [Colab runtime limits](https://research.google.com/colaboratory/faq.html#resource-limits)

### Save between Colab sessions

Model weights and setup caches go to **My Drive / Model Jutsu** by default. Use the same folder on the next run to reuse those files. The first successful setup saves a ComfyUI package archive under `setup/environments` in Drive. Compatible runtimes restore it to local disk before starting ComfyUI. Existing package caches are migrated automatically. If restoring packages from Drive takes more than two minutes, the notebook downloads and installs them in the runtime. A runtime with a different Python ABI or incompatible base packages prepares its own cache. Enable **Save workspace media** to keep uploads, settings, and exports in Drive too.

When the workspace is idle, run **Finish saving to Google Drive** before deleting the runtime. Wait for the sync confirmation.

## Run in RunningHub

1. Download [Model Jutsu - RunningHub.json](https://raw.githubusercontent.com/PointerSoftware/model-jutsu-colab/main/Model%20Jutsu%20-%20RunningHub.json) and import it in the [RunningHub workspace](https://www.runninghub.ai/workspace).
2. Upload a continuous clip in **Source video** and a portrait in **Reference portrait**. Edit **Swap prompt** to identify the person to replace. Keep the `<Video 1>` and `<Picture 1>` tags.
3. Set **Frames at 24 fps** and the output dimensions. The graph starts with a 124-frame portrait draft at 512 × 896. Click **Run** and get the MP4 from **Save swapped MP4**.

The graph uses the Character Swap V1.5 LoRA, eight sampling steps, and the source audio. If RunningHub flags a missing model, match the filename shown in its loader. Each loader includes the model source. For a video with several shots, trim and run each shot separately.

## Source workflow

[Model Jutsu.json](Model%20Jutsu.json) is the original ComfyUI workflow. The notebook installs the pinned [Model Jutsu custom nodes](https://github.com/ModelChief/ComfyUI-ModelJutsu) and [ComfyUI](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.50.0).
