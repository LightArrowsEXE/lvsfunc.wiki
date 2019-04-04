```Py
NnEedi3(clip: vs.VideoNode, mask=None, strong_mask=False, show_mask=False, strength=1, alpha=0.25, beta=0.5, gamma=40, nrad=2, mdis=20, nsize=3, nns=3, qual=1)
```

| Arguments | Type | Description |
| --------- | ---- | ----------- |
| clip | vs.VideoNode | Clip to filter |
| mask | vs.VideoNode | Pass your own mask to the filter |
| show_mask | bool | Return mask |

## Description
`NnEedi3` performs anti-aliasing on a clip using Nnedi3 and Eedi3. It clamps the "change" done by Eedi3 to the "change" of Nnedi3. This should fix every issue created by Eedi3, like for example:

![](https://i.imgur.com/hYVhetS.jpg)

## Changelog

## Additional features planned
* Rewrite in a way that the things I added actually make sense (I'm pretty sure there's some issues with those mask arguments)