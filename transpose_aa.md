```Py
transpose_aa(clip: vs.VideoNode, eedi3=False)
```

| Arguments | Type | Description |
| --------- | ---- | ----------- |
| clip | vs.VideoNode | Clip to filter |
| eedi3 | bool | Enable or disable Eedi3 |

## Description
`transpose_aa` does anti-aliasing while transposing the picture. This results in far stronger anti-aliasing than through conventional means.

By default the anti-aliasing is done using Nnedi3. You can enable Eedi3 by setting `Eedi3=True`.

## Changelog

## Additional features planned