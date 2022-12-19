AIYA supports swapping between any number of models/checkpoints you have loaded into your Web UI.


On first launch, AIYA will generate a models.csv in its resources folder with a default dummy value, looking like this:
```
display_name|model_full_name|activator_token|native_resolution|compute_multiplier
Default||||
```
This file can be left as-is if not using any model swapping. AIYA will simply take "Default" as whichever current model is loaded into the Web UI.

Adding models
-----
If you'd like to add more models/checkpoints, replace the default value and add lines following the header format: `display_name|model_full_name|activator_token|native_resolution|compute_multiplier`

 - `display_name` is anything you want, except "Default".  
 - `model_full_name` is how it would appear in the Web UI. This includes folder names, if any. You may also use model name only (no file extension nor hash); just make sure it's a unique name.   
 - `activator_token` is any words a model may need to take effect. This can be blank.
 - `native_resolution` is the native resolution of this model as a single number. Leaving this blank will default to 512.
 - `compute_multiplier` is a multiplier on the compute cost for this model. This will reduce the maximum settings and batch count a user can perform using this model. This can be blank.

An example may look like:
```
display_name|model_full_name|activator_token|native_resolution|compute_multiplier
Default|v1-5-pruned-emaonly-float16.safetensors [7b68135d]||
stable_diffusion_v1.5|v1-5-pruned-emaonly-float16.safetensors [7b68135d]||
waifu_diffusion_v1.3|wd-v1-3-float16.safetensors [88058284]||
openjourney_v4|mdjrny-v4.safetensors [038351b1]|mdjrny-v4 style|
stable_diffusion_v2.1_768|v2-1_768-ema-pruned-float16.safetensors [0acd5bea]||768|1.5
redshift_diffusion_v2_768|redshift-diffusion-768.safetensors [d841cc84]|redshift style|768|1.5
```

If a model has multiple activator tokens, you can duplicate the line with each. For example, I have two entries for the same model here:
```
Pixel Sprites|publicPrompts-Pixel-Model.ckpt [916ea38c]|pixelsprite style|
Pixel Scenes|publicPrompts-Pixel-Model.ckpt [916ea38c]|16bitscene style|
```

Notes
-----
While AIYA can load any number of models as choices, Discord will only display the first 25 choices. If you're going over 25, consider a good display_name naming format so models not initially displayed don't get lost in the list.

In the Web UI, there is a setting named "Checkpoints to cache in RAM". If you have enough RAM, this value can be increased to speed up swapping.
