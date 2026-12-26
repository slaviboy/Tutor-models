# Models of the app AI Book Professor

Copies of the AI models that the Android app AI Book Professor downloads. They are kept so that the app still works if a
publisher removes a file or its server is down.

This is not an official distribution of any of these models. Their authors publish them at the addresses in the last
column.

| Release | Model | Size | Licence | Copied from |
|---|---|---:|---|---|
| [`gemma-3-1b-it-v1`](../../releases/tag/gemma-3-1b-it-v1) | Gemma 3 1B by Google DeepMind, for the app's questions and feedback | 584 MB | [Gemma Terms of Use](gemma-3-1b-it/GEMMA_TERMS_OF_USE.md) | [litert-community](https://huggingface.co/litert-community/Gemma3-1B-IT) |
| [`qwen3-0.6b-v1`](../../releases/tag/qwen3-0.6b-v1) | Qwen3 0.6B by the Qwen team of Alibaba Cloud, for the same purpose | 614 MB | [Apache 2.0](qwen3-0.6b/LICENSE.txt) | [litert-community](https://huggingface.co/litert-community/Qwen3-0.6B) |
| [`gemma-4-e2b-it-v1`](../../releases/tag/gemma-4-e2b-it-v1) | Gemma 4 E2B by Google DeepMind, for the same purpose | 2.5 GB | [Apache 2.0](gemma-4-e2b-it/LICENSE.txt) | [litert-community](https://huggingface.co/litert-community/gemma-4-E2B-it-litert-lm) |
| [`supertonic-3-v1`](../../releases/tag/supertonic-3-v1) | Supertonic 3 by Supertone, the voice that reads aloud | 145 MB | [OpenRAIL-M](supertonic-3/LICENSE.txt) | [sherpa-onnx](https://huggingface.co/csukuangfj2/sherpa-onnx-supertonic-3-tts-int8-2026-05-11) |

## Downloading

The model files are only in the releases, not in git. Every file is an unmodified copy, and the app checks its size and
checksum before it uses it.

Gemma 4 is cut into two halves, because GitHub takes no release files of 2 GiB or more. The app joins them by itself. To
do it by hand:

```sh
cat gemma-4-E2B-it.litertlm.part1 gemma-4-E2B-it.litertlm.part2 > gemma-4-E2B-it.litertlm
```

[`SHA256SUMS`](SHA256SUMS) has the checksum of every file, and of the joined Gemma 4. To check what you have downloaded:

```sh
shasum -a 256 -c SHA256SUMS --ignore-missing
```

The releases are immutable: once published, a file cannot be changed. A corrected copy would be a new release that ends
in `-v2`.

## Licences

Each folder contains the licence of its model and a notice that names its authors and origin. Both are also attached to
the release.

Two of the licences restrict what a model may be used for. The restrictions apply to everyone who uses the files or
passes them on:

- **Gemma 3:** Gemma is provided under and subject to the Gemma Terms of Use found at
  [gemma.ai/resources/terms](https://gemma.ai/resources/terms/). By downloading it, you accept these terms, including the
  [Prohibited Use Policy](gemma-3-1b-it/GEMMA_PROHIBITED_USE_POLICY.md).
- **Supertonic 3:** see paragraph 5 and Attachment A of [its licence](supertonic-3/LICENSE.txt).
