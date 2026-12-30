# MuhRec baseline: 04_ct5s375_128lines

`reference.tif`: reference volume for imagingsuite's MuhRec regression baseline (`testing/baselines` in
[imagingsuite](https://github.com/neutronimaging/imagingsuite)).

- Input: `2D/tiff/tomo/04_ct5s375_128lines` (projections `ct5s_00001`–`00375`, open beam and dark current `00001`–`00010`).
- Configuration: imagingsuite `testing/baselines/muhrec/muhrec_04_ct5s375.xml` (centre 399.5, slices 60–66).
- Content: 7 slices, cropped to rows and columns 200–639 of the 834×834 reconstruction; multi-page float32 TIFF,
  shape (7, 440, 440).
- Produced 2026-12-30 with MuhRec built from imagingsuite ab141373 (branch `backprojector-all-projections`) on macOS arm64
  (Apple clang, Qt 6.10.3, Conan profile `macos_arm_clang_17_release`), `MuhRec -f`.
- Replaces the volume of 2026-12-14 (imagingsuite 58574e02). It was made without every 16th projection
  (neutronimaging/imagingsuite#4), its gray values are about 6 % lower. imagingsuite versions without this fix need it: use
  TestData b2300709.
