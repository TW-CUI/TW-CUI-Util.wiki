# Usage

The following is a more in-depth explanation of each node, its INPUTS, configurable values, and OUTPUTS.

## Common SDXL Resolutions

![Common SDXL Resolutions Node](https://github.com/TW-CUI/TW-CUI-Util/assets/327952/da12b280-c907-40ff-9a58-ae1220ce8d2e)

This node makes it easy to select width and height for common SDXL model resolutions.

### Inputs

None

### Configurable Values

 - `dimensions` - A combo-box that allows you to select from the following resolutions (and their orientations, specified for reference to others):
   - 640 x 1536 (Portrait)
   - 768 x 1344 (Portrait)
   - 832 x 1216 (Portrait)
   - 896 x 1152 (Portrait)
   - 1024 x 1024 (Square)
   - 1152 x 896 (Landscape)
   - 1216 x 832 (Landscape)
   - 1344 x 768 (Landscape)
   - 1536 x 640 (Landscape)

### Outputs

 - `width` - `INT` datatype, containing the specified width (in pixels).
 - `height` - `INT` datatype, containing the specified height (in pixels).

## Generation Parameters

![Generation Parameter Node](https://github.com/TW-CUI/TW-CUI-Util/assets/327952/e18f8c0e-1933-4028-b467-228e88be592c)

This node combines numerous items together, to allow selection of the model/checkpoint to load, the VAE to load, image width, image height, sampling steps, CFG scale, Sampler to use, Scheduler to use, and the seed to use, as well as select how to handle the seed after generating.


### Inputs

None

### Configurable Values

 - `ckpt_name` - The model/checkpoint filename to use with this workflow.
 - `vae_name` - The VAE filename to use with this workflow.
 - `image_width` - The width of the image (in pixels) to generate. Default is `1024`.
 - `image_height` - The height of the image (in pixels) to generate. Default is `1024`.
 - `sampling_steps` - The number of sampling steps to take. Default is `25`.
 - `cfg` - The CFG scale (how strictly to adhere to the prompt). Default is `8.00`, minimum is `0.00`, max is `20.00`.
 - `sampler_name` - The sampler to use for image sampling.
 - `scheduler_name` - The scheduler to use for image sampling. Default is 'normal'.
 - `seed` - The seed value to use for the sampler. Default is `-1` which will generate random values.
 - `control_after_generate` - Added automatically by ComfyUI. Determines how to change the seed value with each generation. Options are:
   - `fixed` - Do not change the seed after generation/queueing.
   - `increment` - Increment the seed value after generation/queueing by `1`.
   - `decrement` - Decrease the seed value after generation/queueing by `1`.
   - `randomize` - Randomly generate a new seed. This is the default chosen by ComfyUI.

### Outputs

 - `MODEL` - `MODEL` datatype, the loaded checkpoint/model.
 - `CLIP` - `CLIP` datatype, the loaded CLIP for the checkpoint/model.
 - `VAE` - `VAE` datatype, the loaded VAE.
 - `LATENT` - `LATENT` datatype, an empty latent image to provide to KSampler, etc. of the specified width and height.
 - `SAMPLER` - `COMBO` datatype, the selected Sampler to use.
 - `SCHEDULER` - `COMBO` datatype, the selected Scheduler to use.
 - `model_name` - `STRING` datatype, the filename of the selected checkpoint/model.
 - `model_hash` - `STRING` datatype, the last 10 characters of the computed SHA512 sum of the model. Loads from `(ComfyUI root)/model_hashes.json` if present, otherwise is calculated and stored in that file during run.
 - `vae_name` - `STRING` datatype, the filename of the selected VAE.
 - `vae_hash` - `STRING` datatype, the last 10 characters of the computed SHA512 sum of the VAE (if available). Loads from `(ComfyUI root)/vae_hashes.json` if present, otherwise is calculated and stored in that file during run.
 - `width` - `INT` datatype, the width of the generated image.
 - `height` - `INT` datatype, the height of the generated image.
 - `steps` - `INT` datatype, the number of sampling steps.
 - `cfg` - `FLOAT` datatype, the CFG scale specified.
 - `sampler_name` - `STRING` datatype, the name of the selected sampler. Necessary for metadata saving.
 - `scheduler` - `STRING` datatype, the name of the selected scheduler. Necessary for metadata saving.
 - `seed` - `INT` datatype, the seed used.


## Prompts

![Prompts node](https://github.com/TW-CUI/TW-CUI-Util/assets/327952/75d99e6e-4bcf-43a1-8ef3-a4a8ace8856b)

### Inputs

#### Required

 - `CLIP` - `CLIP` datatype, the `CLIP` produced during model loading (either from ComfyUI Load Checkpoint, or this repository's Generation Parameters)

### Configurable Values

 - **Required** - MUST be provided by user
   - `prompt` - A multi-line `STRING` defining the positive prompt for the generation.
 - **Optional** - May be provided by the user, but can be omitted and left 'empty'.
   - `neg_prompt` - A multi-line `STRING` defining the negative prompt for the generation.

### Output Values

 - `prompt` - `STRING` datatype, containing the specified prompt.
 - `neg_prompt` - `STRING` datatype, containing the specified negative prompt, or an empty string if no negative prompt was provided.
 - `POSITIVE` - `CONDITIONING` datatype, contains the CLIP Text Encoded form of the prompt to provide `CONDITIONING` for KSampler or such.
 - `NEGATIVE` - `CONDITIONING` datatype, contains the CLIP Text Encoded form of the negative prompt to provide `CONDITIONING` for KSampler or such.
 
