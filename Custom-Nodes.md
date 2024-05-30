# What custom nodes are provided by this repository?

There are three 'categories' of custom nodes provided by this repository:

 - 'Generation' nodes (`generation`)
 - 'Image' nodes (`images`)
 - 'Utility' nodes (`util`)

## Generation Nodes

Generation nodes are designed to make it easier to generate images either by providing one central place for all generation parameters (EXCEPT for prompts), and to provide output metadata if you desire to use the 'Image' nodes' save functions.

The following are 'generation' nodes:

 - **Checkpoint / VAE Loader** - Provides a single place to load the checkpoint/model and VAE, and provides metadata related to them.
 - **Checkpoint / VAE / LoRA Loader** - Provides a single place to load the checkpoint/model, VAE, and a single LoRA chained to the model, as well as metadata output.
 - **Common SDXL Resolutions** - Provides easy selection of common SDXL resolutions known to work with nearly all SDXL models.
 - **Generation Parameters** - An 'all in one' node that provides the selection of generation parameters for use in other nodes, and to provide metadata to the 'Save Image (Advanced)' node in this repository.
 - **Prompts** - A simple two-item node that allows providing the positive and negative prompts to provide to KSampler or otherwise. Provides these both as full strings for metadata usage, and as a `CONDITIONING` item for passing to KSampler or such for the generation conditioning.

## Image Nodes

Image nodes are nodes that have something to do with output images after VAE decoding and generation, and provide mechanisms for saving images.

The following are 'image' nodes:

 - **Save Image** - A simple save image node that allows you to define a filename format, time format (if you use the time substitution variable in the prefix), and whether to save metadata from ComfyUI (such as the workflow, etc.) into the image.  Only outputs PNG files into the base output directory for ComfyUI.
 - **Save Image (Advanced)** - Heavily inspired by [giriss/comfy-image-saver](https://github.com/giriss/comfy-image-saver), this is a more advanced node that lets you select the output file type, provide additional metadata from other nodes, decide whether to store metadata in the image at all, provide custom output directories under ComfyUI's base output directory, and other more complicated and advanced functionality when it comes to saving images.

## Utility Nodes

Utility nodes are other nodes that really don't serve any major purpose other than to make your life easier by providing different base datatype items as nodes.  This allows you to create custom workflows where you need to pass a single item into numerous other locations simultaneously but need base data types to be passed.

The following are 'utility' nodes"

 - **FLOAT Literal** - Allows specifying a FLOAT value that can be passed to other nodes.
 - **INTEGER Literal** - Allows specifying an INTEGER value that can be passed to other nodes.
 - **STRING Literal** - Allows specifying a non-multiline STRING value that can be passed to other nodes.
 - **STRING Literal (Multiline)** - Allows specifying a multiline STRING value that can be passed to other nodes.