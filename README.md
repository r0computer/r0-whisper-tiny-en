# @r0computer/whisper-tiny-en

A small English speech-recognition model in ONNX format: quantized encoder and decoder, vocabulary, and the
generation and preprocessing configs. About 40 MB in total, small enough to run in a browser tab.

r0 uses it with `@r0computer/onnxruntime-web` for voice input that is transcribed on your device.

## Install

```sh
npm install @r0computer/whisper-tiny-en
```

## Files

| File | What it is |
|---|---|
| `encoder_model_quantized.onnx` | audio encoder (log-mel spectrogram in, hidden states out) |
| `decoder_model_quantized.onnx` | text decoder |
| `vocab.json` | token vocabulary |
| `config.json`, `generation_config.json`, `preprocessor_config.json` | model, decoding and audio settings (16 kHz mono, 80 mel bins) |
| `SHA256SUMS` | SHA-256 of every file |

## Quick start

Serve the files from your own origin, check them against `SHA256SUMS`, then load the encoder and decoder with an
ONNX runtime and run greedy decoding over 30-second windows of 16 kHz mono audio.

## Security notes

- Check each file's SHA-256 before use (r0 pins the hashes in its app).
- Models can transcribe wrongly; show the text to the user before acting on it.

## Licence

MIT (see LICENSE). Repackaged by r0, 2026; the files are unchanged.
