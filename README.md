# TITHE: Gemma 4 E2B in a 1 GB file

TITHE runs Google's Gemma 4 E2B, a 10.25 GB AI model, from a single file of 999.5 MB. On an RTX 3050 laptop it uses 976 MB of graphics memory and writes 18 to 20 tokens per second, roughly 14 words.

This version is for English and programming. Everything runs on your own PC, without an internet connection.

## Start it

1. Download `TITHE.zip` from the [latest release](https://github.com/Addy199904/gemma-4-E2B-TITHE/releases/latest) and unzip the whole `TITHE` folder.
2. Double-click `start-tithe.bat`. The chat page opens in your browser after a few seconds.
3. To stop it, close the black window.

If Windows says it protected your PC, choose **More info**, then **Run anyway**. Windows shows this for programs it does not know yet.

You need:

- Windows 10 or 11, 64-bit
- an NVIDIA graphics card with at least 2 GB of memory and a current driver
- about 1.5 GB of free normal memory and 1.1 GB of disk space

There is nothing to install. Python is included, and only TITHE uses it.

TITHE has been tested on one PC so far, an RTX 3050 laptop. Other NVIDIA cards from the GTX 900 series on should work. Their first start can take longer, and they may use a little more graphics memory.

### Options

Type these in a command window opened in the `TITHE` folder:

| Command | What it does |
|---|---|
| `start-tithe.bat --cli` | Chats in the window instead of the browser. |
| `start-tithe.bat --ctx 16384` | Doubles the length of a conversation. Every 1,000 extra tokens take about 4 MB more graphics memory, so this goes above 1 GB. |
| `start-tithe.bat --port 8095` | Uses another port if 8090 is taken. |

Normally a conversation can be 8,192 tokens long, roughly 6,000 words.

## What was left out

Part of the saving comes from leaving things out, the rest from compression:

| Part of the model | Original | Kept | In the TITHE file |
|---|---|---|---|
| Main layers | 3.76 GB | 3.76 GB | 0.79 GB |
| Per-word table | 4.70 GB | 2.10 GB | 0.14 GB |
| Word embedding | 0.81 GB | 0.36 GB | 0.06 GB |
| Image and sound parts | 0.95 GB | none | none |
| Everything else | 0.03 GB | 0.03 GB | 0.01 GB |
| **Total** | **10.25 GB** | **6.25 GB** | **1.00 GB** |

- It cannot handle images, sound or video.
- It cannot write other languages. It keeps 117,088 of the original's 262,144 word pieces: English, code, symbols, maths, emoji and common names. Words it does not know are split into smaller pieces, so nothing you type is lost.

## Results

"Original" is Google's full model. "GGUF" is a small ready-made version for llama.cpp, Unsloth's UD-IQ2_M. It keeps every language, which is part of why it is bigger. Neither it nor TITHE includes images and sound. All tests are in English or code.

| | Original | TITHE | GGUF |
|---|---|---|---|
| File size | 10.25 GB | 1.00 GB | 2.29 GB |
| **Same next word as the original** | | | |
| English chat | | 93.2% | 77.8% |
| Coding chat | | 95.5% | 83.0% |
| Plain text and code | | 88.6% | 67.9% |
| **Written answers** | | | |
| Python problems solved (HumanEval, 163 of 164) | 82.2% | 84.0% | 56.4% |
| School maths solved (GSM8K, 192) | 83.3% | 82.8% | 66.1% |
| Short Java programs that compile (of 50) | 45 | 47 | 22 |
| Short C++ programs that compile (of 50) | 44 | 37 | 38 |
| **Multiple choice** | | | |
| Easy science (ARC-Easy, 600) | 90.7% | 87.5% | 78.0% |
| Hard science (ARC-Challenge, 1,000) | 72.9% | 71.1% | 56.4% |
| General knowledge (MMLU, 1,400) | 54.6% | 52.4% | 45.2% |
| Common sense (HellaSwag, 600) | 54.3% | 54.5% | 47.2% |

TITHE stays close to the original, except that fewer of its C++ programs compiled. Part of that may be chance, because word by word it follows the original's C++ answers as closely as its Java and Python answers. Gaps of a few points can be chance too, so TITHE is not better than the original at Python or Java.

How this was measured, on an RTX 3050 laptop with 4 GB:

- The numbers in brackets say how many questions were used. The wording of the questions also changes such scores, so compare them with each other and not with scores published elsewhere.
- **Same next word:** the models read the same 66,000 word pieces of text that was not used for compression. The table shows how often they put the same next word first as the original.
- **Written answers:** every model always took its most likely next word, and an answer could be 2,048 tokens long. The GGUF ran in llama.cpp. The original does not fit on this card, so it and TITHE ran in a test program that holds the weights in 8-bit form. The C++ programs were checked with Microsoft's compiler, the Java programs with javac.
- **The other tests** ran in the same kind of test program for all three models.
- **Check of the test program:** TITHE's own program picked the same next word as the test program at 99.5% of 84,000 places. For the GGUF, llama.cpp did so at 98.8% of 2,160 places.

## How it works

1. **Trellis-coded weights with entropy coding.** Each weight becomes a small whole number. An 8-state trellis decides which numbers are allowed next, which gains accuracy for free, and range coding (rANS) packs them at about 3.4 bits each. Every choice weighs the bits it costs against the damage it does to the model's answers. That damage is measured on English conversations and coding sessions written by the original model.
2. **Errors are steered.** When one weight is rounded, the following ones are adjusted to cancel the error where the model is sensitive. This is done along the inputs and also across outputs and neurons.
3. **The per-word table gets bits by usage.** 4.7 GB of the original is a table with 8,960 numbers for each word piece. Those numbers are close to random, so they cannot be squeezed by finding patterns. Common words get up to 6 bits per number, rare ones half a bit, and removed ones nothing. Inside each word, the numbers that matter most to the answers are stored more exactly. A reading test then finds the words the model would misread most and gives them more space.
4. **Weights are never unpacked in graphics memory.** The graphics card decodes the stream inside its registers while multiplying. Four weights are decoded at a time without branches, and the rare special case is detected and redone.
5. **The per-word table stays in normal memory.** Only the few kilobytes a word needs are sent to the card.
6. **TITHE decides the split.** It measures how much one more megabyte helps in the main layers, the word embedding and the per-word table, and grows each until the gain is equal everywhere, within 1 GB for the file and 1 GB of graphics memory.
7. **Tuned against the original.** The scales, norms and offsets around the stored numbers are adjusted until the compressed model's predictions match the original's more closely. This adds only 0.4 MB to the file.
8. **Repeated text is checked 16 words at a time.** When an answer repeats something from the chat, as code edits do, the engine guesses the next words from the earlier text and checks them in one pass.

## What is new and what is not

Known before and used here: rANS coding, trellis-coded quantization, error feedback from second-order statistics (GPTQ and others), trellis source codes, vocabulary trimming, and guessing repeated text (prompt lookup). Recent papers with related ideas: [EntQuant](https://arxiv.org/html/2601.22787), [EntroPack](https://arxiv.org/pdf/2609.34185), [MINE](https://arxiv.org/pdf/2611.09424), [lossless fused decoding](https://arxiv.org/pdf/2606.15789), [SpAx](https://arxiv.org/pdf/2610.02598).

I have not found these elsewhere, but I only did a limited search:

- The trellis search keeps separate error feedback for every candidate path and includes the bit cost in each decision.
- One setting balances the whole core, weighted by how much each part changes the model's answers, and the split between layers and tables follows from the same rule.
- Error shaping on both sides of a matrix, including across neurons.
- The per-word table as a trellis source code whose rate follows word usage, with usage estimated from the original model's own predictions.
- Moving the error of such a code onto the numbers that matter least, at a fixed size per word, and repairing words by a reading test.
- Branch-free group decoding with redo on the graphics card, and row scales hidden inside the coder's starting state.

## Limits

- It is a small model, and compression makes it slightly weaker. It gets facts, maths and code wrong at times, so check anything important and compile the programs it writes, above all in C++.
- About 4% of its word pieces, mostly rare names and terms, can be misread when the text around them gives no hint.
- Unpacking the weights while calculating costs speed. A card with room for a bigger version of the model can run that one faster.

## License

- **The TITHE program** (the `tithe` folder and `start-tithe.bat`): Copyright © 2026 the author of TITHE. All rights reserved. You may download and run it. Anything else, such as changing, sharing or selling it, needs the author's permission. See `LICENSE-TITHE.txt`.
- **The compressed model:** Apache License 2.0, the same as Google's Gemma 4. See `LICENSE-MODEL.txt`.
- **Changes and other software:** `NOTICE.txt` lists what was changed in the model and the other software included.

This package is not made or endorsed by Google.
