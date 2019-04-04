```Py
stack_compare(*clips: vs.VideoNode, width=None, height=None, stack_vertical=False)
```

| Arguments | Type | Description |
| --------- | ---- | ----------- |
| clips    | vs.VideoNode | Video clips to compare |
| width | int | Width to resize the clips to |
| height | int | Height to resize the clips to |
| stack_vertical | bool | Enable or disable stacking clips vertically |

## Description
`stack_compare` is used for comparing clips through stacking. This works well for comparing two sources that you need to match perfectly (for example for dehardsubbing).

## Changelog

## Additional features planned
* Add simple marking
* Add option to output a diff alongside the returned clips
* compare luma/chroma