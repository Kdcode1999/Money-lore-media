# Kokoro-82M voice model for Money Lore

The narrator model the daily runs use (`tools/tts.py` in the studio repo), kept on this branch so publishing
never downloads it and the weekly prune of `main` never touches it.

- `kokoro-v1.0.fp16.onnx` (split into `.part0` + `.part1`, joined in order): the fp16 ONNX export of
  [hexgrad/Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) v1.0 with phoneme durations, from the
  `model-files-v1.1` release of [thewh1teagle/kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx).
  SHA-256 of the joined file: `f3a290d384fbb27966d462905c71a46cef9e5fd00516b40df32a0b4afe77ac96`
- `voices-v1.0.bin`: the 54 voice styles, same release.
  SHA-256: `bca610b8308e8d99f32e6fe4197e7ec01679264efed0cac9140fe9c29f1fbf7d`

Kokoro-82M is released under the Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0) by hexgrad;
kokoro-onnx is MIT-licensed. The files are unmodified apart from the split.
