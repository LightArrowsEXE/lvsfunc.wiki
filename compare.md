```Py
compare(clip_a: vs.VideoNode, clip_b: vs.VideoNode, frames: int, mark=False, mark_a=' Clip A ', mark_b=' Clip B ', fontsize=57)
```

| Arguments | Type | Description |
| --------- | ---- | ----------- |
| clip_a    | vs.VideoNode | Clip A (usually `src`) |
| clip_b    | vs.VideoNode | Clip B (usually `filtered`) |
| frames    | List[int] | Frames to compare |
| mark | bool | Mark the frames with text |
| mark_a | str | Text to mark `clip_a` with |
| mark_b | str | Text to mark `clip_b` with |
| fontsize | int | Fontsize for `mark_a` and `mark_b` |

## Description
`compare` is a function intended to compare two frames from `src` and `filtered` or from two different encodes. It creates a list of clip_a (A) and clip_b (B)'s given frames. For example, if you gave `frames` 3 ints, like for example `[100, 200, 300]`, it will output the following: 
```
#: 0      1      2      3      4      5
--------------------------------------------
F: A[100] B[100] A[200] B[200] A[300] B[300]
```

Currently you can only give it two clips.

## Changelog

## Additional features planned
* Figure out better way to handle `mark`
* Allow for infinite clips without it breaking
* Add option to output a diff alongside the returned frames
* compare luma/chroma