# Usage

The following is a more in-depth explanation of each node, its INPUTS, configurable values, and OUTPUTS.

## Checkpoint / VAE Loader

![image](https://github.com/TW-CUI/TW-CUI-Util/assets/327952/3e353020-5d77-44ba-b336-990043fbf83e)

This node provides one central space to load MODEL, CLIP, and VAE, and **DOES NOT** make assumptions of which VAE to load. It requires the VAE to be specified.

### Inputs

None

### Configurable Values

All these values are required.

 - `ckpt_name` - The filename of the checkpoint/model to load. Autopopulated with all known checkpoints/models (NOT LoRAs, though) in the models directory.
 - `vae_name` - The filename of the VAE to load. Autopopulated with all known VAEs in the VAE(s) directory (including TAESD and TAESDXL VAEs).

### Output Values

 - `MODEL` - `MODEL` datatype, the loaded model/checkpoint.
 - `CLIP` - `CLIP` datatype, the loaded CLIP for the model/checkpoint.
 - `VAE` - `VAE` datatype, the loaded VAE.
 - `model_name` - `STRING` datatype, the filename of the loaded model/checkpoint.
 - `model_hash` - `STRING` datatype, the last 10 characters of the SHA256 hash sum of the model.Calculated automatically if not in known hashes. Returns 'unknown' if we can't open and calculate the VAE for some reason. Known hashes based on full file paths, stored in `(ComfyUI Root)/model_hashes.json`.
 - `vae_name` - `STRING` datatype, the filename of the loaded VAE.
 - `vae_hash` - `STRING` datatype, the last 10 characters of the SHA256 hash sum of the VAE. Calculated automatically if not in known hashes. Returns 'unknown' if TAESD/TAESDXL, and 'unknown' if we can't open and calculate the VAE for some reason. Known hashes based on full file paths, stored in `(ComfyUI Root)/vae_hashes.json`.

## Checkpoint / VAE / LoRA Loader

![Checkpoint / VAE / LoRA Loader node](https://github.com/TW-CUI/TW-CUI-Util/assets/327952/4a95191f-59ec-4fac-b832-6020b4995573)


This node provides one central space to load MODEL, CLIP, and VAE, and **DOES NOT** make assumptions of which VAE to load. It requires the VAE to be specified. It also allows you to specify a LoRA to apply to the model and applies it to the output MODEL and CLIP objects.

### Inputs

None

### Configurable Values

All these values are required.

 - `ckpt_name` - The filename of the checkpoint/model to load. Autopopulated with all known checkpoints/models (NOT LoRAs, though) in the models directory.
 - `vae_name` - The filename of the VAE to load. Autopopulated with all known VAEs in the VAE(s) directory (including TAESD and TAESDXL VAEs).

### Output Values

 - `MODEL` - `MODEL` datatype, the loaded model/checkpoint.
 - `CLIP` - `CLIP` datatype, the loaded CLIP for the model/checkpoint.
 - `VAE` - `VAE` datatype, the loaded VAE.
 - `model_name` - `STRING` datatype, the filename of the loaded model/checkpoint.
 - `model_hash` - `STRING` datatype, the last 10 characters of the SHA256 hash sum of the model.Calculated automatically if not in known hashes. Returns 'unknown' if we can't open and calculate the sum for some reason. Known hashes based on full file paths, stored in `(ComfyUI Root)/model_hashes.json`.
 - `vae_name` - `STRING` datatype, the filename of the loaded VAE.
 - `vae_hash` - `STRING` datatype, the last 10 characters of the SHA256 hash sum of the VAE. Calculated automatically if not in known hashes. Returns 'unknown' if TAESD/TAESDXL, and 'unknown' if we can't open and calculate the VAE for some reason. Known hashes based on full file paths, stored in `(ComfyUI Root)/vae_hashes.json`.
 - `lora_name` - `STRING` datatype, the filename of the loaded LoRA.
 - `lora_hash` - `STRING` datatype, the last 10 characters of the SHA256 hash sum of the LoRA.  Calculated automatically if not in known hashes. Returns 'unknown' if we can't calculate the sum for some reason. Known hashes based on full file paths, stored in `(ComfyUI Root)/lora_hashes.json`.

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

![Generation Parameters node](https://github.com/TW-CUI/TW-CUI-Util/assets/327952/869deda8-6148-450c-926f-3596326003a2)

This node combines numerous items together, to allow selection of the model/checkpoint to load, the VAE to load, image width, image height, sampling steps, CFG scale, Sampler to use, Scheduler to use, and the seed to use, as well as select how to handle the seed after generating.


### Inputs

None

### Configurable Values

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

 - `LATENT` - `LATENT` datatype, an empty latent image to provide to KSampler, etc. of the specified width and height.
 - `sampler_name` - `COMBO` and `STRING` datatypes, the selected Sampler to use.
 - `SCHEDULER` - `COMBO` and `STRING` datatypes, the selected Scheduler to use.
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
 
