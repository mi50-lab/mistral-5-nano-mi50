# Measurements

**Two cards (Felix's machine): 2× MI50 32 GB, 150 W limit per card, PCIe 3.0 x8, i7-7700, 64 GB RAM. Experts in MXFP4, nearly everything else in Q8_0. Mode `safe`, 27 December 2026, unless a section says otherwise.**

## What is in which format

Counted from the header of the model file, 98.5 billion values:

| Part | Values | In the file | On the cards |
|---|---:|---|---|
| Experts | 94.85 % | MXFP4, 4.25 bit | the same |
| Projections, shared experts, output | 5.11 % | BF16 | Q8_0, converted while loading (404 matrices) ¹ |
| Norms, router, small tables | 0.05 % | FP32 | FP32, the router also in BF16 without loss ² |

¹ The word table stays in BF16, in system RAM. One projection is also kept in FP32 for reading.<br>² Every router value in this file fits into BF16 exactly. Writing uses that copy, reading a turned FP32 copy and, for short remainders, FP16.

## Speed on two cards

**Through the server,** 30 everyday questions one after the other, reading included, no randomness, low thinking level: 47,473 tokens in 225 seconds, **211 tokens per second**, twice in a row with the same answers. Question by question the median is 206. All 30 answers ended on their own. The questions are in [`tools/everyday/questions.jsonl`](../tools/everyday/questions.jsonl): household, operations, writing, knowledge, reasoning, four programming tasks and two longer texts. We wrote them for this measurement. To repeat it, start the server and run `tools/everyday.py`.

An older set of ours, which we cannot publish because it is about our own homes, gave 184. Four of its questions are programming tasks with 88 automatic tests, and this version passes all of them.

**In the check program,** 256 tokens each, no randomness, average of three passes in one session:

| Prompt | Reading t/s | Writing t/s, plain | Writing t/s, one token guessed ahead |
|---|---:|---:|---:|
| short 1, 40 tokens, German | – | 172 | 205 |
| short 2, 47 tokens, German | – | 172 | 235 |
| short 3, 36 tokens, English | – | 172 | 194 |
| short 4, 36 tokens, English | – | 173 | 211 |
| operating log, 6,099 tokens | 2,411 | 164 | 230 |
| operating log, 14,023 tokens | 2,403 | 160 | 223 |

With guessing switched on, reading is about 1 % slower (2,380 and 2,369), because the guessing part has to read the text too. The three passes of a line differed by less than 0.8 %.

**Long texts through the server:** 180,447 tokens read at 1,791 tokens per second, then written at 152. The whole request took 104 seconds. A new question about a 14,000-token text it already knows starts after 0.9 instead of 6.2 seconds, with the same answer as without that memory.

## Several chats at once

The server computes **two chats in one step**. More of them take turns after about 1.5 seconds, and a waiting chat keeps its place in system RAM. The same 30 everyday questions, no randomness, reading included:

| | All together | Same answers as alone |
|---|---:|---:|
| one after the other | 211 tokens/s | |
| two at a time | **250 tokens/s** | 30 of 30 |
| four at a time ¹ | 246 tokens/s | 30 of 30 |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/chats-dark.svg">
  <img src="images/chats-light.svg" width="640" alt="Bar chart, 30 everyday questions through the server: 211 tokens per second one chat after the other, 250 with two chats at once, about 125 for each.">
</picture>

A step for two chats takes about 8 milliseconds, a step for one 5.8: a large part of it is loading weights, and both chats use the same ones. In exchange the pair does not guess ahead. So each of the two chats writes at about 125 tokens per second, and somebody who is alone keeps the full speed.

**How long somebody waits for the answer to begin** (`tools/chats.py`):

| | First text after |
|---|---:|
| free server | 0.08 s |
| while a long answer is written for somebody else | **0.10 s**, before 13.7 s ¹ |
| while a text of 28,239 tokens is read for somebody else | 0.9 s |
| going on with that chat after another one | 0.5 s |

In the last row it is the first piece of the thinking. When the short question came in, the long answer paused for 0.09 seconds. A question with a picture stopped it for about a second in our test, until the answer to it was done.

**What this costs:** each of two chats can use half of the context, about 98,000 tokens. A longer one runs alone and takes turns with the others. One with pictures runs alone to its end. `CHAT_MEMORY` sets how much RAM the waiting chats may use, 50 chats needed 9.6 GiB in our test. When it is full, the oldest waiting chats have to be read again. Very short ones are often read again anyway, that costs almost nothing.

¹ Mode `full`, 27 December. "Before" is the build without these changes, with a long answer of 3,000 tokens. `tools/chats.py` asks for 1,500, so the old server would take about half as long there.

## With randomness

The server draws its words with the randomness Mistral recommends (temperature 1.0, min-p 0.005) unless you change it. For that it needs the 64 most likely tokens of every step. Until 26 December this took a slower search than the one without randomness. Then [garanews](https://github.com/mi50-lab/mistral-5-nano-mi50/pull/2) sent a better way: the fast search already finds the largest value in each of 256 parts, and the 64th largest of these is a safe lower limit. One more pass over the row then finds all candidates.

We measured it on our cards the same evening, mode `safe`, 150 W, both ways in the same program, tokens per second:

| Written after | Plain, before | Plain, now | Guessing, before | Guessing, now |
|---|---:|---:|---:|---:|
| short question, 40 tokens | 157 | 170 | 164 | **188** |
| operating log, 6,099 tokens | 150 | 162 | 186 | **212** |
| program code, 6,128 tokens | 151 | 161 | 173 | **195** |
| long text, 28,000 tokens | 140 | 150 | 162 | **179** |

Since 27 December the 30 questions run at **205 tokens per second** with randomness, reading included.

1,024 tokens each, 512 after the long text. "Guessing" means one token guessed ahead, as the server does. **Through the server,** the 30 everyday questions with randomness went from 176 to **200 tokens per second**, reading included (42,150 tokens, one run each). We stopped the answers at 4,096 tokens there, which cut two of them off. `tools/everyday.py --seed 101` asks the same way with a higher limit.

**The words stay the same** for the same seed, in every one of these runs and in all 30 answers. We also compared 6,900 rows of candidates from the new way with an exact sort: no difference. If too many candidates fall into one group, the step uses the former kernel. After a short question that is rare. After the 28,000 tokens it happened in about one of five steps per card, which is probably why the gain is smaller there. We forced this way out as well, with the same words.

## Two ways between the cards

The cards can exchange their results through system RAM (`safe`), or write them directly into each other's memory (`full`), which needs [other firmware](FULL-BAR.md) and [another kernel](KERNEL-P2P.md). The same build, the same cards, one after the other in the same night:

| Tokens per second | `safe` | `full` |
|---|---:|---:|
| 30 everyday questions through the server | 211 | 213 |
| four short prompts, plain | 172 | 174 |
| four short prompts, one token guessed ahead | 211 | 214 |
| 6,099 tokens, reading | 2,411 | 2,447 |
| 6,099 tokens, writing with one token guessed ahead | 230 | 232 |
| 14,023 tokens, reading | 2,403 | 2,439 |
| 14,023 tokens, writing with one token guessed ahead | 223 | 225 |

**The largest difference is 1.5 %,** and both write the same words. Two things made that possible: the kernels fetch everything else before they wait for the other card, and while reading, the copy engine fetches the other card's half from RAM while the compute units keep working. Before that, `safe` was up to 10 % slower.

**On unmodified cards expect a little less.** Our cards show all 32 GB over PCIe, with the original firmware it is only 16 GB. As far as we can tell from its source, ROCm then keeps the start data of our kernels in system RAM instead of on the card. We imitated this on our cards with `ROC_ENABLE_LARGE_BAR=0`, on 25 December, three prompts, two runs each: the same words, reading unchanged, **writing 3.5 % slower, and 2.7 % slower with guessing.** We have not run this build with the original firmware ourselves.

Both runs used our cards with the new firmware. `safe` needs nothing of what that firmware or the kernel change: [the first independent rebuild](https://github.com/mi50-lab/mistral-5-nano-mi50/issues/1) ran on unmodified cards with a stock kernel.

## Unmodified cards at 130 W

Measured by [garanews](https://github.com/mi50-lab/mistral-5-nano-mi50/issues/1) on 28 December 2026: 2× MI50 32 GB with the original firmware (VBIOS `113-D1631711-100`, 16 GB visible over PCIe), **130 W** limit per card, PCIe 3.0 x16, 2× Xeon E5-2699A v4, 512 GB RAM, the stock kernel 6.8 of Ubuntu. Mode `safe`, `CONTEXT=262144`, `CHAT_MEMORY=32`, one token guessed ahead, through the server.

### From a short question to a full context

| Tokens in the context | Reading t/s | Time to read | Writing t/s, before | Writing t/s, now | The same, no randomness |
|---:|---:|---:|---:|---:|---:|
| 947 | 1,788 | 0.5 s | 196 | **195** | 191 |
| 3,786 | 2,083 | 1.8 s | 187 | **186** | 184 |
| 9,407 | 2,134 | 4.4 s | 186 | **187** | 182 |
| 20,558 | 2,127 | 9.7 s | 162 | **182** | 192 |
| 41,268 | 2,041 | 20.2 s | 158 | **180** | 191 |
| 62,633 | 1,976 | 31.7 s | 155 | **177** | 191 |
| 83,555 | 1,917 | 43.6 s | 151 | **175** | 189 |
| 102,954 | 1,864 | 55.2 s | 146 | **171** | 182 |
| 133,152 | 1,789 | 74.4 s | 141 | **168** | 187 |
| 163,216 | 1,723 | 94.8 s | 134 | **163** | 177 |
| 204,551 | 1,637 | 125.0 s | 127 | **159** | 173 |
| 246,571 | 1,557 | 158.3 s | 122 | **156** | 169 |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/long-texts-dark.svg">
  <img src="images/long-texts-light.svg" width="760" alt="Line chart, tokens per second while writing at 130 W per card: with the index in seven launches from 196 after 947 tokens down to 122 after 246,571, with the index in three launches from 195 down to 156.">
</picture>

"Before" is this repository at `bfa2089`, "now" adds [the index in three launches](https://github.com/mi50-lab/mistral-5-nano-mi50/pull/3). Reading does not use it and stays the same.

**How it was measured:** each text was read once from the beginning. Then the server wrote five answers of 800 tokens each about it, low thinking level: two programming tasks with two seeds each at temperature 1.0 and min-p 0.005, and one answer without randomness. The writing speeds do not include reading. Single answers were up to 6 % away from the average of their line. The texts are C++ headers, about 164,000 tokens of them. The two longest texts repeat a part of these.

### Reading long texts

The table above shows reading before [the faster choice of positions](TUNING.md#reading-on-two-cards). Same machine on 30 December, the same program with and without `readindex`, each text read from the beginning:

| Tokens | Before | Now | Before, t/s | Now, t/s | |
|---:|---:|---:|---:|---:|---:|
| 20,560 ¹ | 9.67 s | 9.60 s | 2,127 | **2,142** | +0.7 % |
| 63,729 ¹ | 32.44 s | 31.19 s | 1,965 | **2,043** | +4.0 % |
| 104,829 | 57.07 s | 53.73 s | 1,837 | **1,951** | +6.2 % |
| 163,218 ¹ | 95.67 s | 87.75 s | 1,706 | **1,860** | +9.0 % |
| 247,445 | 160.75 s | 143.47 s | 1,539 | **1,725** | +12.0 % |

After each text the server wrote one answer without and one with randomness, up to 300 tokens each. All had the same words with both. The speed of writing did not change.

¹ Average of two runs in opposite order, the others were measured once.

On 2 January [the scores in one launch](TUNING.md#reading-on-two-cards) were timed on the same machine. The same program ran with and without `fastscore`, always with `readindex`. These figures come from PR #8, before the threshold was raised from 8,832 to 8,850 keys.

| Tokens | Before | Now | Before, t/s | Now, t/s | |
|---:|---:|---:|---:|---:|---:|
| 3,788 | 1.97 s | 1.97 s | 1,924 | 1,921 | the same |
| 7,522 | 3.52 s | 3.52 s | 2,138 | 2,136 | the same |
| 20,560 | 9.73 s | 9.65 s | 2,114 | **2,130** | +0.8 % |
| 63,729 | 30.79 s | 30.20 s | 2,070 | **2,110** | +1.9 % |
| 104,829 | 53.72 s | 52.20 s | 1,951 | **2,008** | +2.9 % |
| 163,218 ² | 86.99 s | 83.40 s | 1,876 | **1,957** | +4.3 % |
| 253,756 ² | 146.53 s | 138.09 s | 1,732 | **1,838** | +6.1 % |

A new message of 11,000 to 13,000 tokens in a chat that was read before: +2.7 to +3.6 % after 63,000 tokens, +7.0 to +7.6 % after 163,000. All answers had the same words with both.

² Measured once, the others at least twice.

### Two long chats at once

Both chats write 800 tokens about different texts that the server has read before. Tokens per second of both together, including the end of the text, which has to be read again:

| Tokens in each chat | One after the other | Two at once, before | Two at once, now |
|---:|---:|---:|---:|
| 20,559 | 162 | 186 | **203** |
| 41,269 | 148 | 168 | **180** |
| 62,634 ¹ | 125 and 135 | 141 and 155 | **153 and 168** |
| 83,556 | 113 | 126 | **139** |
| 112,534 | 104 | 114 | **122** |
| 128,173 | 107 | 118 | **129** |

All answers had the same words as when the chats ran alone. "Before" is the step for two chats with the index in seven launches. With `CONTEXT=262144` each of two chats can use 131,072 tokens.

A short question got its first word after **0.14 s** while a long answer was being written after 62,634 tokens, and after **3.6 s** while 102,963 new tokens were being read for somebody else. One run each.

¹ Measured twice. How much of the end is read again differs from run to run.

### Four hours without a stop

One to three clients at once, texts up to 204,557 tokens, clients that hang up in the middle, and a clean restart about every half hour:

| | |
|---|---:|
| requests | 819, of them 97 cut off on purpose |
| written / read ² | 585,261 / 18,179,927 tokens |
| answers compared with those of the same question asked alone | 521 of 521 equal |
| restarts | 7 |
| errors or stops | 0 |
| whole answer to a short question, 60 tokens at most | 1.5 s in the middle, 9.4 s at worst |
| hottest value of the cards' own sensors | 86 °C chip, 79 °C memory |

² Without the requests that were cut off.

This ran on `bfa2089` with the faster index for one and for two chats, plus a small local change to the server that does not touch the engine. An earlier version of the index, on an older build, stopped once with `TP2 push: host timeout` on 27 December. The cause is not known, and it has not happened again ([pull request 3](https://github.com/mi50-lab/mistral-5-nano-mi50/pull/3)).

**Not measured:** the power of the whole computer, and pictures.

## Energy

Measured on 27 December 2026 in mode `safe` with a smart plug that feeds the whole computer: two MI50 at a 150 W limit, i7-7700, and a third, small card that watches cameras and keeps running. One value every 5 seconds, one and a half to four minutes per line.

| | Tokens/s | At the wall | Per 1,000 tokens ¹ | Tokens per kWh ¹ |
|---|---:|---:|---:|---:|
| writing, plain | 172 | 447 W | 0.74 Wh | 1.4 million |
| writing, one token guessed ahead | 200 | 448 W | 0.64 Wh | 1.6 million |
| reading, 14,023 tokens | 2,401 | 454 W | 0.05 Wh | 18 million |
| model loaded, nothing to do ² | – | 115 W | – | – |

¹ Counted over the whole measuring time, with reading the question and the short pauses between the runs. So it is a little more than watts divided by speed.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/energy-dark.svg">
  <img src="images/energy-light.svg" width="620" alt="Bar chart, watt hours at the wall for 1,000 tokens: writing with one token guessed ahead 0.64, plain writing 0.74, reading 0.05.">
</picture>

The cards' own sensors showed 148 to 152 W each. Writing: one short prompt, 1,800 tokens each time, 9 and 13 passes. Reading: the same text 36 times, twice in each of 18 passes, measured from the second time on. With guessing, the value depends on the text like the speed does: a text that is easier to guess needs less.

On 24 December the same measurement gave 0.78, 0.69 and 0.06 Wh. Since then we changed the engine and also settings of our machine, so the difference does not come from the engine alone.

² Measured on 24 December.

The third card is a special case of our machine: a GTX 1060 that watches cameras. Its own sensor shows about 20 W, and 6 W when it has nothing to do. All values for the whole computer on this page include it. By that sensor, 1,000 written tokens would need about 0.03 Wh less without it. We have not measured that at the wall.

### Which power limit saves most

The same 30 everyday questions through the server, no randomness, on 27 December 2026. Each limit ran twice, from 150 down to 100 W and back up. All 30 answers were the same in all eight passes. Mode `full`, with the build we use at home. At 150 W it was about 1 % faster than the build from this repository (216 instead of 213 tokens per second). We have not looked for the reason.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/power-dark.svg">
  <img src="images/power-light.svg" width="760" alt="Bar chart: at 150, 125, 110 and 100 W per card the engine writes 216, 202, 189 and 176 tokens per second and needs 0.60, 0.55, 0.52 and 0.51 Wh for 1,000 tokens.">
</picture>

| Limit per card | Writing | At the wall | Per 1,000 tokens | Reading, 17,400 tokens |
|---:|---:|---:|---:|---:|
| 150 W | 216 tokens/s | 466 W | 0.60 Wh | 2,222 tokens/s |
| 125 W | 202 (−6 %) | 400 W | 0.55 Wh | 2,036 |
| 110 W | 189 (−12 %) | 353 W | 0.52 Wh | 1,893 |
| 100 W | 176 (−18 %) | 322 W | 0.51 Wh | 1,785 |

The reading column was measured through the server, with a build from before we [reordered the kernels](TUNING.md). The build from this repository, started without the server, read faster at 110 W: 2,165 tokens per second for a text of 4,096 tokens and 2,084 for 16,384 in mode `full`, 2,139 and 2,064 in `safe`. Each is the middle of five runs from 27 December.

**125 W is a good compromise:** 6 % slower, 9 % less energy (calculated before rounding). The step from 110 to 100 W saves only another 2 % and costs 7 % of the speed. In money it is almost nothing: 110 instead of 150 W saves 81 Wh in one million tokens. A computer that needs 1 W less while it waits saves more than that in four days.

### 150 or 110 W per card, with long thinking

While the cards answered the [GPQA questions](BENCHMARK.md), we lowered the limit for the last passes. All passes in this table are complete, with the same 198 questions, high thinking, randomness and one token guessed ahead, on 25 and 26 December 2026:

| Limit per card | Passes | Tokens/s, reading included | At the wall | Per 1,000 tokens | Correct |
|---:|---:|---:|---:|---:|---:|
| 150 W | 2 | 172 | 438 W | 0.71 Wh | 180 and 180 of 198 |
| 110 W | 1 | 157 | 335 W | 0.59 Wh | 181 of 198 |

**110 W costs 9 % of the speed and saves 16 % of the energy per token.** Do not compare these values with the table above: these are long answers with randomness, and the third card had nothing to do in these runs.

## Four cards

**Preliminary.** Four MI50 32 GB in Oktay's machine, 150 W limit per card, PCIe 3.0 x8, no randomness, 512 tokens, average of three runs, 27 December 2026:

| Prompt | Mode | Reading t/s | Writing t/s, plain | Writing t/s, one token guessed ahead |
|---|---|---:|---:|---:|
| short, 40 tokens | `full` | – | 210.2 | 235.9 |
| | `safe` | – | 203.4 | 228.3 |
| 6,099 tokens, operating log | `full` | 3,058 | 200.8 | 267.8 |
| | `safe` | 2,464 | 195.5 | 261.2 |

In `full` the cards write directly into each other's memory, in `safe` they exchange through system RAM. For each prompt, all twelve runs wrote the same words, in both modes. No card got hotter than 56 °C. The two modes ran one after the other, not in turn. The program was bound to the cores and the memory of the first of the two processors with `numactl`, which the script does not do by itself. The card that failed the [card test](CARD-TEST.md) ran with 25 mV more, as in the experiments in which it made no mistake. That is not a repair we can recommend.

The build of 24 December wrote up to 1.3 % slower in `full` and read 0.5 % faster. With that build we also measured a text of 6,128 tokens of code: 199.6 tokens per second plain, 252.6 guessing. That text is not in this repository. In an earlier, slower version the cards drew 99 to 119 W while writing. We have not measured this again with this build.

With randomness, a newer version of this program with the [faster search](#with-randomness) went from 222 to 227 tokens per second after a short question and from 245 to 250 after 6,099 tokens, with one token guessed ahead. The gain is smaller than on two cards, because the four-card engine had half of this improvement already. The program in this repository always takes the most likely token, so you cannot repeat these two values with it yet.

To repeat it, stop everything else on the cards and run `MODELS=/path/to/models tools/measure-four.sh`. It takes the short prompt and the first text of the table, three passes each with and without guessing, and checks that all six write the same words. To compare `safe` with `full`, run it once for each and compare the last column of the two tables. That can find errors that come and go, but not a card that is wrong in the same way every time. It uses mode `safe`. `MODE=full` needs [all 32 GB over PCIe](FULL-BAR.md) and a [kernel that allows it](KERNEL-P2P.md). For `safe` you should need neither, but Oktay's machine had both, so we could not test it without them.

**Why preliminary:** one of the four cards gives a wrong number now and then ([card test](CARD-TEST.md)). We repeated 18 long answers of an earlier version with every card in another role, and all of them came out word for word the same. We compared the words, not every number behind them. So we found no effect on our results, but a rare single error is still possible. We will repeat the runs in this table once all four slots have passed the test. The four-card engine is a program for measuring so far, not a chat server.

## How exact is it

Several kernels add up the same numbers in another order or with other rounding than the plain ones. So "the same bits" is no longer a useful measure. We compared with the most exact path we have instead: four cards, all fast reading kernels off, sums in FP32.

We let that path answer 19 prompts, 15,201 tokens in total, and then asked the two-card engine at every one of these positions which token it would have chosen:

| | Other choice than the exact path | Mean loss |
|---|---:|---:|
| our kernels until 23 December | 274 of 15,201 | 0.20029 |
| this build | **223** of 15,201 | 0.19911 |

It was closer on 13 texts, further away on 3 and equal on 3 (sign test, p = 0.02). We have not looked at each of the differences. The exact path ran on the four-card machine described above, so this comparison will be repeated as well.

**The same words every time:** without randomness the six texts of `tools/measure.sh` gave the same tokens in every run, with and without guessing. The script compares yours with ours. This holds as long as the prompt is read in the same pieces: another piece size rounds differently and can change words.

**Exception:** follow-up questions in a running chat. The server remembers intermediate states and continues reading in other pieces, which rounds differently. The answer can then differ in single words.

## An earlier blind test

On 22 December two AI models, GPT-6.3 Astra and Claude Opus 5.5, compared answers of the slower and the faster reading kernels, 90 pairs from 30 tasks, without knowing which was which. Points: 210 to 212 and 224 to 228 of 270. **No consistent preference, and that is all it says.** 90 pairs cannot rule out a small difference, and it was an earlier build than this one.

## Public benchmark

GPQA Diamond 91.0 % with high thinking, average of four passes. 25 of the 792 answers had stopped at the limit for thinking. We asked these again with 61,440 instead of 49,152 tokens, and it did not help: 90.8 %. HumanEval+ 93.5 % and IFBench 74.2 % with low thinking, averages of three passes. All numbers: [BENCHMARK.md](BENCHMARK.md).
