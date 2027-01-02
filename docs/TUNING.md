# Every change, and what it did

**150 W limit per card, experts in MXFP4, nearly everything else in Q8_0. Two cards: Felix's machine, PCIe 3.0 x8. Four cards: Oktay's machine, PCIe 3.0 x8 as well.**

✅ in this build · ❌ tried and left out · ⬜ not built yet

**Do not add the percentages up.** Each one compares with the version right before it, or with the reference of that hour. Some later kernels replace earlier ones. Unless a line says otherwise, all values come from our own cards, without randomness, and most from two or three runs. Below about 1 % the position of a kernel in memory matters as much as its code: we moved unchanged kernels around and got differences of up to 3 % between two builds. Names in `code` are the switches in the source, many of them are German.

## Writing on two cards

**18 and 19 December, the foundation**

| | Change | Effect |
|---|---|---:|
| ✅ | Nearly everything but the experts in 8 instead of 16 bit | +26 % |
| ✅ | Guess one token ahead (after 6,099 tokens even +36 %) | +18 % |
| ✅ | Merge small kernels: experts, mixer, shared expert | +13 % |
| ✅ | Write directly into the other card instead of through system RAM, as in our first version ² | +11 % |
| ✅ | Faster mixer kernels for the pass that checks two tokens | +6 % |
| ✅ | Record the sequence of kernels once and replay it | +5 % |
| ✅ | Smaller packets between the cards, BF16 instead of FP32 | +5 % |
| ✅ | Spread attention over more compute units (only medium and long prompts) | +38 to +70 % |

² That was before the kernels sent their results themselves. Today mode `safe` also goes through system RAM and is about 1 % slower than `full` on our cards.

**The night to 22 December, together +37 %**

| | Change | Switch | Effect |
|---|---|---|---:|
| ✅ | Experts load the next weights while they are still computing | `vdownlds` | +5.1 % |
| ✅ | Spread the search for the most likely token over 64 workgroups (at first only without randomness, [since 26 December](#writing-on-two-cards) always) | `argmax64` | +4.0 to 4.4 % |
| ✅ | Load weights ahead of time | `vgemv` | +3.8 % |
| ✅ | Expert part in 7 instead of 13 kernel starts, three steps | | +0.8 to 3.1 % each |
| ✅ | A smaller vocabulary, only for guessing | `dhead` | +2.7 % |
| ✅ | Fewer instructions per expert | `vup2`, `fp4fast` | +2.3 % |
| ✅ | Mix and convert in one step | `hcq8` | +1.7 % |
| ✅ | Choose the experts faster | `gselect` | +1.3 % |
| ✅ | Two experts at once | `uppair` | +1.0 to 1.4 % |
| ✅ | Router weights read in BF16 instead of FP32. All 45,613,056 values fit exactly, nothing is rounded. Idea from GCNStrata | `rbf16` | +1.0 % |

**23 December.** "Plain" is one token per pass, "guessing" is the pass that checks two.

| | Change | Switch | Plain | Guessing |
|---|---|---|---:|---:|
| ✅ | Compute while the cards exchange. Idea from quartz PR 48 | `NEBENHER` | +17 % | – |
| ✅ | The search over 64 workgroups for the plain path too | `argmax64` | +5.6 % | – |
| ✅ | Pass values between lanes with DPP instead of through local memory | `DPP` | +3 % | +1 to 2.5 % |
| ✅ | Separate kernels for each packet format, the card no longer checks it for every number | `FEST` | +3 % | +2.3 % |
| ✅ | Fetch arriving data in one go instead of word by word. Idea from quartz PR 48 | `ZUGLEICH` | +2.6 % | +1 % |
| ✅ | Expert part and state in fewer starts | `KETTE` | +2.5 % | +1.5 % |
| ✅ | Attention in fewer starts, after long prompts | | +4 % | +2 % |
| ✅ | A kernel sends its result itself instead of waiting for the next start | `POST`, `POST2` | +1.1 % | +1.7 % |
| ✅ | Two small steps share the card better. Together with the line above +2.0 to 2.8 % | `KURZ` | – | – |
| ✅ | Choose the experts with half the comparisons, and compute them in smaller groups when there is one token | `WAHL`, `UP32` | +1.6 % | +1 % |
| ✅ | Shorter code in the largest kernels, measured together with two smaller changes | `DOWN5` | – | about +1 % |
| ✅ | State update in one kernel | | +0.7 to 1.4 % | no change |
| ✅ | Find the important positions faster, after long prompts | `topkpos` | +1 to 1.6 % | +0.4 to 0.9 % |

**24 December.** The first two concern the moment when a kernel waits for the other card.

| | Change | Switch | Plain | Guessing |
|---|---|---|---:|---:|
| ✅ | Ask the own memory for everything the next step needs before waiting for the other card | `VORWEG` | +2.2 to 2.7 % | +1.5 to 1.8 % |
| ✅ | No separate "finished" flag. The mailbox holds a value that cannot occur in a sum, and each lane sees by itself when its numbers have arrived | `MARKE` | +3.3 to 4.5 % | +2.2 to 2.8 % |

The second one only works if a 32-bit number from the other card never shows up half new. We tested that with 4.1 billion numbers over PCIe and 3.6 billion through system RAM. Over PCIe the cards looked about three million times in the middle of an arrival. No number was half new. A fault built in on purpose was reported.

The rest of that night went into shorter machine code. It started with [a question and a time chart](HOW-IT-WAS-MADE.md).

| | Change | Switch | Plain | Guessing |
|---|---|---|---:|---:|
| ✅ | Shorter machine code in the kernels that write, for example 5 instead of 8 instructions to unpack 4-bit weights | | +2.8 to 4.2 % | +2.0 to 4.8 % |

**26 December, with randomness.** Measured on another machine: HP Z840, two unflashed MI50 at **130 W**, PCIe 3.0 x16, mode `safe`.

| | Change | Switch | Effect |
|---|---|---|---:|
| ✅ | Keep the search over 64 workgroups when sampling, and take its 256 partial winners as a threshold: one more pass finds the 64 candidates, instead of a radix select that reads the row up to five times | `top64` | +12 %, after 22,000 tokens +10 % |

The words stay the same for the same seed: 24 of 24 runs of `nemochonk-tp2` (6 of them with the way out forced), and 33 of 33 HumanEval+ answers (18,794 tokens) through the server. `check_top` in `tests/nemochonk-tp2.cpp` found the exact candidates in every row it checked. If more than 16 candidates fall into one workgroup, the step uses the former kernel. `QZ_TOP64_CAP=2` forces that way out, for tests.

**Added on 27 December,** measured from the 24th on in mode `full`, with the same words in every run.

| | Change | Switch | Plain | Guessing |
|---|---|---|---:|---:|
| ✅ | The guess first looks at one bit per weight, and only the two best of every 64 rows are computed in full. A wrong guess costs time, never a word: the check decides. | `SIEVE` | −0.5 % | +2.4 to 3.2 % |
| ✅ | Another order of the same instructions in 31 kernels: [how we found it](#the-order-of-instructions) | | +0.8 to 0.9 % | +0.2 to 0.3 % |
| ✅ | With randomness: neighbouring words go to different groups of the search. The way out to the former kernel was not needed once in our runs, before it was up to one of five steps | `top64` | 0 to +0.5 % | 0 to +0.5 % |
| ✅ | A processor core that waits for a card sleeps 5 microseconds between two looks. Saves 18 W at the wall, because no core runs at full speed just to wait | `QZ_PAUSE` | −0.1 to −0.2 % | −0.1 to −0.3 % |

The first improvement from outside came from [garanews](https://github.com/mi50-lab/mistral-5-nano-mi50/pull/2): `top64`. On our cards, at 150 W, it brought 13 to 15 % with one token guessed ahead and 7 to 8 % without, after 28,000 tokens 11 and 7 %: [MEASUREMENTS](MEASUREMENTS.md#with-randomness).

**28 December, long texts.** Same machine as for the table of 26 December: HP Z840, two unflashed MI50 at **130 W**, PCIe 3.0 x16, mode `safe`. Compared with the build of 27 December, one token guessed ahead.

| | Change | Switch | Effect with randomness, by tokens already in the context |
|---|---|---|---|
| ✅ | The index of the attention in three launches instead of seven: four keys per wave, a histogram of the scores on the way, then count and write | `fastindex` | −0.6 to +1 % up to 9,000; +12 % at 20,000; +15 % at 63,000; +17 % at 103,000; +21 % at 163,000; +28 % at 247,000 |
| ✅ | The same three launches in the step for two chats | `fastindex` | both chats together, reading included: +7 to +10 % between 20,000 and 125,000 tokens each |

Both cards score every key and choose the 2,048 best on their own, so this time grows with the text. The new kernels give the same scores bit for bit and the same positions in the same order, for one or two rows while writing. Each step fills a histogram of the scores, which names the bin of the last winner. Only the keys in that bin are compared exactly. If more than 1,024 keys share it, for example many equal scores, one block divides the bin further: slower than before, but still exact.

## Reading on two cards

| | Change | Switch | Effect |
|---|---|---|---:|
| ✅ | 8 instead of 16 bit | | +14 to 20 % |
| ✅ | Weights packed more densely, attention in larger blocks and three smaller ones | `packed`, `pf8`, `wyscan`, `woq8`, `fp4fast` | +8 % |
| ✅ | Larger pieces and faster attention ¹ | `pfmat`, `wyinv`, `rows2048` | +24 to 26 % |
| ✅ | Two halves in turn: one computes while the copy engine sends the other. Idea from quartz PR 48 | `HAELFTEN`, `SDMA` | +10 % |
| ✅ | The same 4,096-token pieces with guessing | `STUECK` | +6 % |
| ✅ | Convolution, eight rows per group | `FALTUNG` | +0.5 % |
| ✅ | Through system RAM: the copy engine fetches the other card's half while the compute units keep working. Before, a kernel read it word by word | `RAM` | +9 % |
| ✅ | Router and expert sums in FP32 instead of FP16 ¹ | `DICHT32`, `SLOT32` | −1 % |
| ✅ | Shorter machine code, inputs spread over four banks of local memory | | +3 % |
| ✅ | Weights through scalar registers when at least 64 groups share them, and a fixed order of the kernels in memory ³ | `QZ_PF_SKALAR` | +0.9 % |
| ✅ | Another [order of instructions](#the-order-of-instructions) in the reading kernels, 27 December | | +4.8 % |
| ✅ | The important positions of long texts in two reads of the scores instead of five, 30 December ⁴ | `readindex` | the same up to 16,384 tokens; +0.7 % at 20,000; +4 % at 64,000; +6 % at 105,000; +9 % at 163,000; +12 % at 247,000 |
| ✅ | The scores of the index in one launch of our own instead of a rocBLAS product and a reduction, 2 January ⁵ | `fastscore` | the same up to 8,000 tokens; +0.8 % at 20,000; +2 % at 64,000; +3 % at 105,000; +4 % at 163,000; +6 % at 254,000 |

³ The order (`patches/kernel-order-2.txt`) follows the path of one token. It does not make the kernels faster. It keeps new kernels from moving the old ones around, which alone can change the speed by about 1 %.

⁴ Whole texts read from the beginning, on two unflashed MI50 at 130 W: [MEASUREMENTS](MEASUREMENTS.md#reading-long-texts). While reading, every row chooses its 2,048 best scores. Beyond 16,384 positions a row no longer fits in the registers, and the former kernel read it five times, with one block per compute unit. Now the first read fills a histogram. The second collects every score from the bin of the last winner upwards in local memory, and the rest happens there. With 34 instead of 101 registers three blocks share a compute unit. The list is the same, in the same order. If more than 1,024 keys share the last bin, the block divides it by the bits of the keys: slower, but still exact. Shorter rows keep the former kernel, which is faster there.

⁵ The [measurements](MEASUREMENTS.md#reading-long-texts) used `readindex` with and without `fastscore`. rocBLAS wrote four products per score into the card's memory, and a second kernel read them back. The new kernel keeps them in registers, takes the queries from scalar registers and reads the keys once for up to 64 rows.

The scores are the same bit for bit, but only where rocBLAS takes its fast kernels, and that depends on the number of rows as well. At 8,832 keys it still rounds after every product for two rows, but after every second one for 64. So `fastscore` needs an even number of keys from 8,850 on in every rocBLAS call it replaces, and the rocBLAS from `get-rocm.sh` (5.8.0.d8756483) with its own choice of kernels. Everywhere else the engine keeps rocBLAS. If the version or a setting for the choice of kernels does not fit, it says so when it loads the model. It cannot notice replaced tables of the same version. On one MI50 we compared the scores of more than 9,000 different combinations of rows and keys from 8,850 to 262,144 and found no difference. The switch `scoreall` uses the new kernel for all lengths and with any rocBLAS. It is off, because the words can change.

¹ These round differently from the kernels we had before. All of them together are closer to the exact path: [MEASUREMENTS](MEASUREMENTS.md#how-exact-is-it).

## The order of instructions

The compiler has to put the instructions of a kernel into some order, and it guesses what is fast. It does not measure. So we did, on 27 December:

1. A program translates every kernel into many versions. The calculation stays the same, only the order of the machine instructions differs: another strategy of the compiler, or an empty barrier somewhere in a hot loop.
2. The real engine runs, and at every launch of a kernel one of its versions is picked at random. The profiler times each launch.
3. The best version of each kernel has to win again in a second run. The first run alone is not enough: with hundreds of versions, some look good by chance.

We tried 1,721 different versions of 28 kernels, over 5 million launches. 20 of the 31 kernels below come from this search. For the other 11 we only compared the compiler's own strategies, in a smaller first test. The three largest reading kernels became 4 to 6.5 % faster, small ones up to 8 %. A wrong order can cost a lot: one strategy made a kernel 44 % slower. A second round with 2,001 more versions found only about 0.5 %, which is within the noise, so we left it out.

**Measure in the running engine.** The same kernel replayed alone took 36 instead of 27 microseconds, and the differences between its versions were two to three times smaller.

The build puts them in: [`patches/kernel-variants-2.txt`](../patches/kernel-variants-2.txt) is the list, [`scripts/reorder-kernels.py`](../scripts/reorder-kernels.py) does the work. Kernels that write into the other card are never touched. The programs that search for the versions are not in this repository yet.

## Four cards

Measured on Oktay's machine with four MI50 at 150 W. **Preliminary:** one of the four cards was found to compute wrong now and then, see [MEASUREMENTS](MEASUREMENTS.md#four-cards). Where a row names one or two switches, we turned exactly these on and off, usually two or three runs in turn. Only `DICHT32` changed the words, it rounds differently. `FEST`, `MIX`, `VORWEG` and `MARKE` need a build of their own, so the note about positions in memory above applies to them. A range means that the gain depended on what else was switched on, or on the text.

| | Writing | Effect |
|---|---|---:|
| ✅ | The cards tell each other when data has arrived. Before, the computer waited at every exchange, 38 of 64 ms per token. The waiting alone does not explain the whole gain | 3.8 times |
| ✅ | Everything but the experts in 8 instead of 16 bit | +27 % |
| ✅ | A kernel sends its result itself (`POST`, `POST2`) | +5.6 %, guessing +12 % |
| ✅ | Fetch arriving data in one go (`ZUGLEICH`) | +11 to 12 %, guessing +7 to 8 % |
| ✅ | Compute while the cards exchange (`NEBENHER`) | +10 % |
| ✅ | Record the sequence of kernels once and replay it (`GRAPH`) | +10 % |
| ✅ | Last step split over all four cards (`KOPF4`), saves 1.3 GB per card too | +9.5 % |
| ✅ | Guess one token ahead (`MTP`), after long prompts even +34 % | +9 % |
| ✅ | Separate groups for each checked token (`ZEILEN`) | guessing +8 % |
| ✅ | Shorter code, faster choice of experts (`POSTBF`, `WAHL`) | +6 %, guessing +3 % |
| ✅ | Merge small kernels | +6 % |
| ✅ | Shorter kernels, as on two cards | +4.7 % |
| ✅ | Fetch everything else before waiting for another card, and let the numbers show by themselves that they have arrived (`VORWEG`, `MARKE`) | +3.5 % |
| ✅ | Separate kernels for each packet format (`FEST`, `MIX`) | +3.4 to 6.5 %, guessing +2.6 % |
| ✅ | Load weights ahead of time, two steps (`VORLADEN`) | +3.6 and +4.4 % |
| ✅ | DPP instead of local memory | +4 % |
| ✅ | Smaller groups for sending (`KURZ`), weights loaded together (`PAARUP`) | +3.0 and +1.0 % |

| | Reading | Effect |
|---|---|---:|
| ✅ | Large pieces instead of eight tokens at a time | 81 → 517 t/s |
| ✅ | 128 tokens share one pass over the weights (`PFMAT`, `GEMM`) | 2.1 times |
| ✅ | Two halves in turn (`HAELFTEN`, `SDMA`) | +44 % |
| ✅ | Choice of experts in groups (`ROUTERK`) | +21 % |
| ✅ | Serial part in parallel (`WY`) | +15 % |
| ✅ | Important positions read weights a quarter of the size, exactly (`INDEX4`) | +6 % |
| ✅ | Experts in smaller tiles, faster conversion (`KACHEL8`, `VORQ`, `HCEINS`) | +6 to 7 % |
| ✅ | Router and latent projection with FP32 matrices (`DICHT32`) | +5.6 % |
| ✅ | All tiles of a matrix in one launch instead of four at a time (`GEMM=2`), shorter code | +4 % |
| ✅ | Faster convolution (`LESEN`) | +3 to 4 % |

## Everyday use

| | Change | Before | After |
|---|---|---:|---:|
| ✅ | New question about the same 14,000-token text (`ends`) | 6.2 s | 0.9 s |
| ✅ | A short question while a long answer is being written for somebody else: first word (`PAIR`). The long answer had 3,000 tokens before, 1,500 after | 13.7 s | 0.10 s |
| ✅ | Going on with a chat of 65,000 tokens after somebody else used the server: first word (`PARK_GB`) | 30 s | 0.5 to 1.2 s |
| ✅ | Server ready after start, weights loaded in parallel | 205 s | 90 s |
| ✅ | A limit for thinking, 8,192 tokens (`THINK_LIMIT`): benchmark tasks that end without an answer ² | 24 of 524 | 0 of 524 |

² Measured on 22 December with the build of that day, on 524 tasks from HumanEval+, IFBench and LongBench v2, without randomness, cut off at 16,384 tokens. We repeated only the tasks that had needed more than 8,192 tokens. In four of them the answer then repeats itself until the cut-off. With the randomness Mistral recommends, we have not seen such a loop, neither in 48 attempts on the 24 hardest tasks nor in the 1,572 answers of the [benchmark](BENCHMARK.md).

## What did not work

| | Idea | Two cards | Four cards | Why |
|---|---|---:|---:|---|
| ❌ | Guess two tokens ahead | −9 to −19 % | −1 to −10 % | the second guess is right too rarely. Four cards: 10 % after a short prompt, 1 % after a long one. In an earlier build it was 21 and 13 % |
| ❌ | Guess three tokens ahead | −17 to −29 % | −34 % | the same |
| ❌ | Leave out uncertain guesses (`ABSTAND`) | −2 to −7 % | −2 % | drops too many right ones |
| ❌ | 72 instead of 100 or 144 sums per token (`SUMMEN72`) | −3 to −10 % | −12 % | larger packets, and nothing left to compute meanwhile |
| ❌ | Send parts of a result early (`FRUEH`) | slower | −14 to −16 % | |
| ❌ | Merge sending and receiving kernels as well | slower | −2 % | |
| ❌ | Short reply to the computer (`RUECKGABE`) | 0 to −1 % | +0.8 % ✅ | |
| ❌ | Load weights in pairs (`PAARUP`) | +0.4 %, guessing −0.2 % | +1.0 % ✅ | |
| ❌ | Faster search for important positions while reading (`INDEX4`) | −1 to −3 % | +6 % ✅ | two cards already have a fast kernel there |
| ❌ | Larger tiles for the experts while reading | −10 % | −6 % | more padding and waiting |
| ❌ | Weights through scalar registers while reading (`QZ_PF_SKALAR`) | +0.9 % ✅ | no difference | |
| ❌ | All experts in one pass, without a second one for small tiles (`KACHEL8=2`) | in use ✅ | −3 % | |
| ❌ | Spread the arriving data over four waves | – | −2 to −4 % | |
| ❌ | Load while computing, in five more kernels | −5.8 % | – | only helps where threads used to wait for each other |
| ❌ | Router in FP16 | −1.3 % | – | rounds as well |
| ❌ | Coarser 8-bit reading (`W8A8`) | +2 % | +8 % | a little less exact, too little gain |
| ❌ | Exchange in 8 bit while reading | – | +12 % | less exact, waits for a blind test |
| ❌ | More weights in 4 bit (`Q4`) while writing | +1 to 7 %, plain +13 to 15 % | – | changes the answers noticeably, waits for a blind test |
| ❌ | The feed-forward part of the picture encoder in 8 bit | 10 to 14 % less time | – | 10 to 20 times the error |

## Not built yet

| | Idea | From |
|---|---|---|
| ⬜ | A chat server for four cards | |
| ⬜ | Three or four chats in one step. Two already work, more of them take turns | |
| ⬜ | While reading, skip the padding for experts that have no token | GCNStrata |
| ⬜ | Context memory in 8 bit, saves card memory | |
