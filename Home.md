# TW-CUI-Util - TW-ComfyUI Utility Nodes

Welcome to the wiki for the TW-ComfyUI Utility Nodes!

## What is TW-CUI?

TW-CUI is a short-name for **T**homas **W**ard **C**omfy**UI**, the namespace of which is reserved on ComfyUI Registry and for all of teward's custom ComfyUI projects that are published for everyone's usage.  There are other repositories of custom ComfyUI nodes NOT intended for public consumption, but all will be under the TW-CUI namespace!

## What is TW-CUI-Util?

TW-CUI-Util is a collection of custom nodes created to assist in various utility functions.  Primarily, it is designed to make generating images and providing all requisite components for KSampler (such as seed, scheduler, etc.) as well as metadata for models and VAEs easier to produce, reducing the workflow from several standard nodes in ComfyUI into only a handful of nodes.  This set of nodes also includes "save image" nodes that allow for slightly more customization for quick saving (like the standard Save Image node from ComfyUI), but also an advanced version that allows publishing all metadata available and provided to the node.  Some metadata is required, others will just be 'empty' if not provided.

### Why build this?

As someone using ComfyUI myself, but coming from an Automatic1111 usage background, I was a little annoyed when I started using ComfyUI that I couldn't *clearly* see all the configuration options for things, like CFG scale, scheduler selection, etc.  While I could provide these in KSampler directly, I couldn't also use that information to populate metadata for the image (with something like [giriss/comfy-image-saver](https://github.com/giriss/comfy-image-saver) which requires manual input of the metadata or passed in as inputs).  So, I decided to build a number of nodes to assist me.  Many are inspired by available items in other custom node projects, but I may not necessarily want all the items that other repository would provide.  So, I've picked ideas and components from other repositories and custom nodes to include in one group package.

## Licensing

This repository and its code are subject to the conditions of the [GNU Public License, version 3.0](https://github.com/TW-CUI/TW-CUI-Util/blob/main/LICENSE), unless otherwise stated in the code (in which case compatible licenses are present for certain snippets of code, such as implementation components borrowed directly from ComfyUI).

## Other Repositories of Interest

These other repositories and projects are important to this repository, either because implementations were inspired by (or borrowed from) these projects, or because those projects contained things I built here as part of this repository:

 - [comfyanonymous/ComfyUI](https://github.com/comfyanonymous/ComfyUI) - The ComfyUI interface for StableDiffusion itself! The whole reason I made this set of custom nodes! Also some of the functionality in these custom nodes use direct or similar code borrowed from ComfyUI's implementations directly.
 - [giriss/comfy-image-saver](https://github.com/giriss/comfy-image-saver) - The reason and inspiration behind the Save Image (Advanced) node in this repository, but with additional improvements added to it to make it more customizable and *not* as heavy with processing times for saving images. Still a worthwhile set of things to refer to, but ultimately needed some improvement in my mind (like changing/setting the compression levels for `Pillow.Image.save`)
 - [rgthree/rgthree-comfy](https://github.com/rgthree/rgthree-comfy) - A very useful set of nodes and optimization parameters to ComfyUI that make things better for processing requests that get complicated. I strongly recommend using these functions alongside mine, but you don't have to. Credit to rgthree, though, for the idea of resetting the random state of the RNG backend on every load/run though!