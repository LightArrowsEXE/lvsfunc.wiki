```Py
quick_denoise(clip: vs.VideoNode, mode='knlm', bm3d=True, sigma=3, h=1.0, refine_motion=True, sbsize=16, resample=True)
```

| Arguments | Type | Description |
| --------- | ---- | ----------- |
| clip | vs.VideoNode | Clip to denoise |
| mode | int, str | Defines what denoiser to use |
| bm3d | bool | Use BM3D for the final denoise, using the denoiser given in `mode` as `ref` |
| sigma | int | BM3D denoising strenght |
| h | float | knlm denoising strenght |
| resample | bool | Dither to 16bit during filtering |


## Description
`quick_denoise` is intended for quick denoising. By default it uses the denoiser selected with `mode` as a `ref` for BM3D.

Modes:
* **1/knlm:** KNLMeansCL
* **2/SMD/SMDegrain:** SMDegrain
* **3/DFT/dfttest:** DFTTest

This will only denoise the Luma.

## Changelog

## Additional features planned
* Its removal. It's a silly wrapper that just makes my life easier, but I'm 100% sure there's a better way to handle denoising