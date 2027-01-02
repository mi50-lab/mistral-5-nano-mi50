# Third-party parts

The build script downloads quartz and llama.cpp from their own sources. The model is not part of this repository and has its own licence ("Mistral 5 Ecosystem Open-Weight License").

| Part | Based on | Licence |
|---|---|---|
| `patches/quartz-mi50.patch` | [gfx906-quartz](https://github.com/iacopPBK/gfx906-quartz), commit `ab957c0` from pull request 48 by DByte308 | MIT |
| `patches/fast-sampling.patch` | written by [garanews](https://github.com/garanews) for this project, [pull request 2](https://github.com/mi50-lab/mistral-5-nano-mi50/pull/2) | MIT |
| `patches/fast-index.patch` | written by [garanews](https://github.com/garanews) for this project. The layout of the scan (16 lanes per key, sums folded with DPP) follows `m5_index.h` of [quartz](https://github.com/iacopPBK/gfx906-quartz) by iacopPBK, commit `0fd8484` | MIT |
| `patches/keep-text.patch` | written by [garanews](https://github.com/garanews) for this project | MIT |
| `patches/keep-text-safe.patch` | written for this project, a small addition to `keep-text.patch` | MIT |
| `patches/fast-reading.patch` | written by [garanews](https://github.com/garanews) for this project. It uses the bins and keys of `fast-index.patch` | MIT |
| `patches/nan-safe.patch` | written for this project, a small correction of a kernel in `quartz-mi50.patch` | MIT |
| `patches/fast-score.patch` | written by [garanews](https://github.com/garanews) for this project. The limit of 8,850 keys and the check of the rocBLAS version were added here | MIT |
| `tools/link-check.cpp` | the write kernel and the message format of our exchange, built on gfx906-quartz | MIT |
| `image/nano-image.cpp` | uses and is compiled together with `tools/mtmd` from [llama.cpp](https://github.com/ggml-org/llama.cpp), commit `a537382` | MIT |
| copying in the source stream, computing while the cards exchange, fetching a packet in one go, splitting the last step over all cards, 8-bit reading, the outline of the 4-bit weights, the half-wave layout of the last mixer step | ideas and in part code from pull request 48, commit `0d1a988`, by DByte308 | MIT |
| `patches/kernel-0458.patch`, the two-line kernel change, also shown in [`docs/KERNEL-P2P.md`](docs/KERNEL-P2P.md) (`drivers/pci/p2pdma.c`) | the Linux kernel. The other kernel change is not in this repository: that page downloads it from the Linux source | GPL-2.0, like the file it changes, see [`LICENSES/GPL-2.0.txt`](LICENSES/GPL-2.0.txt) |
| the switch `rbf16` (router weights in BF16): the check while loading, and reading four half values at once | idea and approach from [GCNStrata](https://github.com/0FL01/GCNStrata), `src/nemo/moe.hpp`, commit `fc05eea`. The lines are our own, but they were written with that file at hand | MIT |
| `tools/benchmark/answers` | answers of Mistral 5 Nano to public test tasks. They can repeat parts of the tasks from [HumanEval+](https://github.com/evalplus/evalplus), [IFBench](https://github.com/allenai/IFBench) and [LongBench v2](https://huggingface.co/datasets/zai-org/LongBench-v2) | HumanEval MIT, HumanEval+ Apache 2.0, IFBench data ODC-BY 1.0 (it includes output of other models, which has its own terms), LongBench v2 Apache 2.0 |

## gfx906-quartz

```
MIT License

Copyright (c) 2026 gfx906-quartz contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## llama.cpp

```
MIT License

Copyright (c) 2023-2026 The ggml authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## GCNStrata

```
MIT License

Copyright (c) 2026 Niko1221 and the Strata contributors

Portions of src/poly/inkling_expf_gfx906.cuh: Copyright (c) 2017-2026, Arm Limited.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
