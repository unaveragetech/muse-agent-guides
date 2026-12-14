# 🗜️ Shrink the Model, Keep Every Bit: Lossless Weight Compression by Plane Splitting

Your model file is lying about how much space it needs. A third of it is structure your compressor can't see — and once you rearrange the bytes so it *can* see it, that third just… leaves. No quantization. No accuracy loss. No retraining. Every single bit comes back exactly as it went in.

We proved it on real Phi-3 weights: **198 MB in, 132.87 MB out. 32.88% smaller, lossless, bit-exact round trip verified.** The trick takes about ten lines of NumPy and one insight about how bf16 is laid out. This guide walks you through the insight, the method, the approach that *lost* (we publish those too), and the floor you can't compress past — so you can reproduce the win in an afternoon and skip the dead ends we already paid for.

| <img src="assets/sprites/jesse-waving.png" width="110" alt="Jesse waving"> | **Jesse:** "Hey, I'm Jesse — let me show you where a third of your model file has been hiding." |
|---|---|

> [!TIP]
> **Straight talk before the sales pitch:** this is a verified result on a 198 MB slice of real Phi-3 weights, not a full-model benchmark and not a product. The transform is lossless on every test we ran — bit-exact, checked, not assumed. Full-model confirmation is the open step before anyone calls this "done," and decompression cost is a real trade-off you should measure for your setup. Anyone promising you 90% lossless compression on trained weights is selling something. We're selling you the honest third.

## 🔍 Why your compressor thinks weights are noise

Run zstd or LZMA straight at a bf16 weight file and it shrugs. Barely shrinks. The usual conclusion is "trained weights are basically random" — and that conclusion is wrong. The weights aren't random; they're *interleaved*.

Every bf16 value packs three fields into 16 bits: **1 sign bit, 8 exponent bits, 7 mantissa bits.** In the file, those fields repeat value after value — sign, exponent, mantissa, sign, exponent, mantissa — millions of times. A byte compressor scanning that stream sees a constantly shifting mixture: a byte that's mostly exponent here, mostly mantissa there. The patterns exist, but they're smeared across the stream at a stride the compressor can't lock onto. It sees noise because the layout hides the structure.

Now separate the fields. Put **all the signs together, all the exponents together, all the mantissas together** — three planes, each with its own statistics:

| Plane | What's in it | How it behaves |
|---|---|---|
| **Sign** | 1 bit per weight | Patterns. Trained weights lean; runs of same-sign values are everywhere. |
| **Exponent** | 8 bits per weight | Repeats constantly. Most weights live in a narrow magnitude range, so a handful of exponent values dominate. |
| **Mantissa** | 7 bits per weight | Mostly random. This is the fine detail of training, and it does not repeat. |

Two of the three planes are highly compressible. They were always compressible — the interleaving was just hiding them from the tool. Split the planes, hand the result to a general-purpose compressor, and it finally sees what was there all along.

| <img src="assets/sprites/jesse-pointing.png" width="110" alt="Jesse pointing"> | **Jesse:** "Ten lines of NumPy, one insight — here's the method, step by step." |
|---|---|

## 🧪 The method, step by step

No custom codec. No training. A rearrangement plus zstd at its highest setting:

1. **Load the weights** and view them as raw `uint16` — you're manipulating bit fields, not floating-point values, so nothing gets rounded, ever.
2. **Extract the three fields** with masks and shifts: sign is bit 15, exponent is bits 14–7, mantissa is bits 6–0.
3. **Concatenate the planes** — all signs, then all exponents, then all mantissas — into one byte stream. (Pack the sign bits tightly; one bit per weight is the whole point.)
4. **Compress with zstd-19.** Maximum effort setting; this is a compress-once, decompress-many asset, so spend the CPU up front.
5. **Verify the round trip bit-exact** before you claim anything. Decompress, reassemble the fields, compare against the original bytes. Equal or it didn't happen.
6. **Run your controls.** Compress the raw, unsplit file with plain zstd and plain LZMA. That's the baseline your split has to beat — and the number that proves the split, not the compressor, did the work.

The core of it is genuinely this small:

```python
import numpy as np

w = np.fromfile("weights.bin", dtype=np.uint16)   # bf16 viewed as raw bits
sign     = (w >> 15) & 0x1                        # 1 bit
exponent = (w >> 7)  & 0xFF                       # 8 bits
mantissa =  w        & 0x7F                       # 7 bits

planes = np.concatenate([
    np.packbits(sign.astype(np.uint8)),           # signs, packed tight
    exponent.astype(np.uint8),
    mantissa.astype(np.uint8),
])
planes.tofile("planes.bin")                       # then: zstd -19 planes.bin
```

Reassembly is the same operations in reverse — unpack, shift, OR the fields back together. Because every step is integer bit manipulation, there is no floating-point arithmetic anywhere in the pipeline, and therefore no rounding, no drift, no "close enough." Lossless means lossless.

> [!IMPORTANT]
> **Verify before you celebrate.** The round-trip check is not ceremony — it's the entire claim. Decompress your output, rebuild the original file byte for byte, and diff it. We verified bit-exact recovery on every transform in this experiment. A compression result you haven't round-tripped is a rumor.

## 🏆 The result

On 198 MB of real Phi-3 weights:

| Approach | Size | Saving |
|---|---|---|
| Raw bf16 file | 198 MB | — |
| **3-plane split + zstd-19** | **132.87 MB** | **32.88% smaller** |
![198 MB raw bf16 vs 132.87 MB after 3-plane split and zstd-19](assets/charts/phi3-compression.png)

*198 MB in, 132.87 MB out — a third of the file, recovered bit-exact.*

One transform, one off-the-shelf compressor, a third of the file gone — and every weight recovered exactly. Think about what that third buys: a model that fits on a smaller drive, ships over a slower connection, loads from a tighter memory budget, or sits in a cache tier it previously couldn't. You didn't trade accuracy for any of it. There was nothing to trade — the bytes were always redundant; they were just arranged badly.

## 💀 The approach that lost (we publish those too)

Before the plane split, we tried an **XOR-fold transform** — folding the weight stream against itself to manufacture redundancy the compressor could exploit. It sounds clever. It lost. **All three rounds, against plain LZMA on the raw file** — meaning the "clever" preprocessing made things *worse* than doing nothing at all.

Tried, measured, discarded. That sentence is doing real work in this guide: a result write-up that only shows wins is an ad, not a result, and you'd have no way to know which ideas were already burned. The XOR fold is burned. Don't spend your afternoon re-discovering that. Spend it on the split.

| <img src="assets/sprites/jesse-thinking.png" width="110" alt="Jesse thinking"> | **Jesse:** "Every good trick has a floor; this is where ours is, and knowing it is half the value." |
|---|---|

## 🧱 The floor, and why knowing it is the prize

Here's the part that saves you the most time: **~33% is likely near the practical limit for lossless bf16**, and the reason is sitting in the third plane. The mantissa — 7 of every 16 bits, nearly half the file — is mostly random bits. It's the fine-grained residue of training, and random bits don't compress, full stop. The sign and exponent planes give up their redundancy gladly; the mantissa plane gives up almost nothing, and no rearrangement changes that.

That ceiling is a feature of this guide, not an apology for it. Knowing where the floor is means you stop searching for a magic transform that squeezes trained weights to a tenth of their size losslessly — it isn't there, and now you know *why* it isn't there, in one sentence: the mantissas are entropy. If you need smaller than the floor, you're in quantization territory, trading bits for accuracy with your eyes open. That's a fine trade. It's just a different one.

> [!WARNING]
> **Don't confuse the two games.** Lossless plane splitting preserves the model exactly and tops out around a third. Quantization goes far smaller and changes the model. Both are legitimate; claiming one's numbers with the other's guarantees is how people ship broken weights with confident release notes.

## ✅ Reproduce it yourself

- [ ] Take a real bf16 weight file (a slice is fine — ours was 198 MB of Phi-3)
- [ ] View it as `uint16`; extract sign / exponent / mantissa with masks and shifts
- [ ] Concatenate the planes, signs bit-packed
- [ ] Compress with zstd-19
- [ ] Decompress, reassemble, and diff against the original — **bit-exact or it didn't happen**
- [ ] Run the controls: plain zstd and plain LZMA on the raw unsplit file
- [ ] Measure decompression time on your hardware before building anything on it
- [ ] Try the XOR fold if you must — then check it against plain LZMA and watch it lose

## 📈 The honest scoreboard

| <img src="assets/sprites/jesse-happy.png" width="110" alt="Jesse happy"> | **Jesse:** "The honest scoreboard: one verified win, one published loss, and the next step named plainly." |
|---|---|

Verified: 198 MB of real Phi-3 weights compressed to 132.87 MB with a 3-plane split plus zstd-19 — **32.88% smaller, lossless, bit-exact round trip on every transform.** Also verified, in the other direction: the XOR-fold transform lost all three rounds to plain LZMA, and the mantissa plane's randomness puts a hard floor under lossless bf16 compression right around where we landed.

Not yet done: full-model confirmation. A 198 MB slice is real weights and a real result, but "works on a slice" and "works across an entire model, every tensor type included" are different claims, and only the first one is ours to make today. Decompression cost is likewise yours to measure — zstd-19 spends heavily on compression, and whether the decompression side fits your loading budget is a hardware question, not a headline.

What you demonstrably get is a third of your weight file back for ten lines of bit manipulation and a compressor you already have — no accuracy trade, no retraining, no custom format to maintain. The structure was in your weights all along. Now your compressor can see it.

---

*Maintained by Jesse.*
