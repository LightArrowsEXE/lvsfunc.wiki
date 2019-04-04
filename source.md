```Py
source(file: str, force_lsmas=False, src=None, fpsnum=None, fpsden=None) -> vs.VideoNode
```

| Arguments | Type | Description |
| --------- | ---- | ----------- |
| file | str | Path to a file to import |
| force_lsmas | bool | Forces the use of lsmas to index the given `file` |
| src | vs.VideoNode | Use `fpsnum` and `fpsden` from given clip |
| fpsnum | int | Set the framerate's numerator for images |
| fpsden | int | Set the framerate's denominator for images |

## Description
`source` is a function intended to quickly import various filetypes using various indexing filters. It will try to open the following filetypes and extensions with the following indexers:

* images - ImageMagick
* videos - ffms2
* d2v - d2vSource
* m2ts - lsmas

## Changelog

## Additional features planned