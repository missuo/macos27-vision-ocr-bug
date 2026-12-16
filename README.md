# macOS 27 Vision OCR bug: mixed Chinese + English text

On macOS 27 (still present in 27.4 build 26D5036g), `VNRecognizeTextRequest` fails on lines that mix Chinese and Latin text:

- With `automaticallyDetectsLanguage = true`, the Chinese part comes back as garbage (`你好，世界` → `1527, ШF`) or is dropped.
- With `recognitionLanguages = ["en-US", "zh-Hans"]`, only the first language seems to be used. Chinese is garbled, and even `macOS 系统更新` returns nothing.
- Only `["zh-Hans", "en-US"]` works.

This breaks apps that use the system OCR engine, such as Bob. Workaround: pick Simplified Chinese as the OCR language instead of auto-detect.

## Reproduce

```sh
xcrun swiftc -O repro.swift -o repro && ./repro
```

The program prints the environment (macOS build, chip, TextRecognition.framework version, system languages), renders the samples into `images/`, and prints every result for each configuration plus a summary. Please include the full output when reporting results from another machine. Use `xcrun swiftc` so the compiler matches the Xcode SDK.

## Results on this machine

Tested on 27.2 Beta 1 (26B5086k, TextRecognition source 446013101000000), 27.2 Beta 3 (26B5101f, source 446015000000000), 27.2 build 26B5112a, 27.2 build 26B118 and 27.2 build 26B123 (all source 446015000000000, unchanged from Beta 3), 27.3 build 26C60 and 27.4 build 26D5036g (both source 447002001000000). The results below are from 26D5036g and are identical to 26C60: 27.4 does not update the TextRecognition model.

27.3 ships an updated TextRecognition model, but the bug is not fixed. Compared with 27.2:

- `iPhone 17 发布会 (28pt)` now passes with `auto-detect` (and its CPU / GPU / Neural Engine variants). The same line at 48pt still fails.
- `你好 Hello World (28pt)` now passes with `auto-detect + [zh-Hans, en-US]`.
- Some garbage output changed (for example `Hello World 你好，世界 (48pt)` with `auto-detect` went from `1527, 5` to `1747, HF`), but it is still garbage.
- `[en-US, zh-Hans]` and the default configuration still fail on every sample, and `macOS 系统更新 (48pt)` still fails in every configuration.
- The first `auto-detect` request after the update took about 60 s (one-time model load). Later runs take about 0.1 s.

### Environment

- macOS: Version 27.4 (Build 26D5036g)
- Chip: Apple M1 Pro
- Model: MacBookPro18,3
- TextRecognition.framework: 157 (source 447002001000000)
- AppleLanguages: ["en-US", "zh-Hans-US"]
- AppleLocale: en_US
- VNRecognizeTextRequest revision: 3, supported: [1, 2, 3]
- Default recognitionLanguages: ["en_US"]
- Supported languages (accurate): ["en-US", "fr-FR", "it-IT", "de-DE", "es-ES", "pt-BR", "zh-Hans", "zh-Hant", "yue-Hans", "yue-Hant", "ko-KR", "ja-JP", "ru-RU", "uk-UA", "th-TH", "vi-VT", "ar-SA", "ars-SA", "tr-TR", "id-ID", "cs-CZ", "da-DK", "nl-NL", "no-NO", "nn-NO", "nb-NO", "ms-MY", "pl-PL", "ro-RO", "sv-SE", "fi-FI", "hi-IN", "mr-IN"]

### Results

#### Hello World 你好，世界 (28pt)

| | Configuration | Time | Result |
|---|---|---|---|
| ❌ | `auto-detect` | 0.25s | `Hello World 1527, ШF` |
| ❌ | `default (no languages set)` | 0.07s | `Hello World 1527, ШF` |
| ❌ | `[en-US, zh-Hans]` | 0.07s | `Hello World 1527, ШF` |
| ✅ | `[zh-Hans, en-US]` | 0.18s | `Hello World 你好，世界` |
| ✅ | `[zh-Hans]` | 0.14s | `Hello World 你好，世界` |
| ✅ | `auto-detect + [zh-Hans, en-US]` | 0.14s | `Hello World 你好，世界` |
| ❌ | `auto-detect, CPU only` | 0.09s | `Hello World 1527, ШF` |
| ❌ | `auto-detect, GPU only` | 0.09s | `Hello World 1527, ШF` |
| ❌ | `auto-detect, Neural Engine only` | 0.09s | `Hello World 1527, ШF` |
| ❌ | `[en-US, zh-Hans], fast` | 0.03s | `Hello World IiJil},` |

#### Hello World 你好，世界 (48pt)

| | Configuration | Time | Result |
|---|---|---|---|
| ❌ | `auto-detect` | 0.08s | `Hello World 1747, HF` |
| ❌ | `default (no languages set)` | 0.08s | `Hello World 1747, HF` |
| ❌ | `[en-US, zh-Hans]` | 0.09s | `Hello World 1747, HF` |
| ✅ | `[zh-Hans, en-US]` | 0.15s | `Hello World 你好，世界` |
| ✅ | `[zh-Hans]` | 0.13s | `Hello World 你好，世界` |
| ✅ | `auto-detect + [zh-Hans, en-US]` | 0.12s | `Hello World 你好，世界` |
| ❌ | `auto-detect, CPU only` | 0.09s | `Hello World 1747, HF` |
| ❌ | `auto-detect, GPU only` | 0.09s | `Hello World 1747, HF` |
| ❌ | `auto-detect, Neural Engine only` | 0.09s | `Hello World 1747, HF` |
| ❌ | `[en-US, zh-Hans], fast` | 0.01s | `Hello World IiJil},` |

#### The quick brown fox 敏捷的棕色狐狸 (28pt)

| | Configuration | Time | Result |
|---|---|---|---|
| ❌ | `auto-detect` | 0.09s | `The quick brown fox TE` |
| ❌ | `default (no languages set)` | 0.09s | `The quick brown fox TE` |
| ❌ | `[en-US, zh-Hans]` | 0.08s | `The quick brown fox TE` |
| ✅ | `[zh-Hans, en-US]` | 0.16s | `The quick brown fox 敏捷的棕色狐狸` |
| ✅ | `[zh-Hans]` | 0.12s | `The quick brown fox 敏捷的棕色狐狸` |
| ✅ | `auto-detect + [zh-Hans, en-US]` | 0.11s | `The quick brown fox 敏捷的棕色狐狸` |
| ❌ | `auto-detect, CPU only` | 0.08s | `The quick brown fox TE` |
| ❌ | `auto-detect, GPU only` | 0.09s | `The quick brown fox TE` |
| ❌ | `auto-detect, Neural Engine only` | 0.09s | `The quick brown fox TE` |
| ❌ | `[en-US, zh-Hans], fast` | 0.02s | `The quick brown fox *lllt*,ÈaJLt` |

#### The quick brown fox 敏捷的棕色狐狸 (48pt)

| | Configuration | Time | Result |
|---|---|---|---|
| ❌ | `auto-detect` | 0.09s | `The quick brown fox ÆSE` |
| ❌ | `default (no languages set)` | 0.08s | `The quick brown fox ÆSE` |
| ❌ | `[en-US, zh-Hans]` | 0.11s | `The quick brown fox ÆSE` |
| ✅ | `[zh-Hans, en-US]` | 0.18s | `The quick brown fox 敏捷的棕色狐狸` |
| ✅ | `[zh-Hans]` | 0.12s | `The quick brown fox 敏捷的棕色狐狸` |
| ✅ | `auto-detect + [zh-Hans, en-US]` | 0.12s | `The quick brown fox 敏捷的棕色狐狸` |
| ❌ | `auto-detect, CPU only` | 0.08s | `The quick brown fox ÆSE` |
| ❌ | `auto-detect, GPU only` | 0.08s | `The quick brown fox ÆSE` |
| ❌ | `auto-detect, Neural Engine only` | 0.09s | `The quick brown fox ÆSE` |
| ❌ | `[en-US, zh-Hans], fast` | 0.01s | `The quick brown fox *l%Att,",ÈILtI` |

#### iPhone 17 发布会 (28pt)

| | Configuration | Time | Result |
|---|---|---|---|
| ✅ | `auto-detect` | 0.12s | `iPhone 17 发布会` |
| ❌ | `default (no languages set)` | 0.05s | `¡Phone 17` |
| ❌ | `[en-US, zh-Hans]` | 0.05s | `¡Phone 17` |
| ✅ | `[zh-Hans, en-US]` | 0.06s | `iPhone 17 发布会` |
| ✅ | `[zh-Hans]` | 0.07s | `iPhone 17 发布会` |
| ✅ | `auto-detect + [zh-Hans, en-US]` | 0.07s | `iPhone 17 发布会` |
| ✅ | `auto-detect, CPU only` | 0.06s | `iPhone 17 发布会` |
| ✅ | `auto-detect, GPU only` | 0.11s | `iPhone 17 发布会` |
| ✅ | `auto-detect, Neural Engine only` | 0.11s | `iPhone 17 发布会` |
| ❌ | `[en-US, zh-Hans], fast` | 0.01s | `iPhone 17` |

#### iPhone 17 发布会 (48pt)

| | Configuration | Time | Result |
|---|---|---|---|
| ❌ | `auto-detect` | 0.07s | `¡Phone 17 1₴` |
| ❌ | `default (no languages set)` | 0.06s | `¡Phone 17 1₴` |
| ❌ | `[en-US, zh-Hans]` | 0.07s | `¡Phone 17 1₴` |
| ✅ | `[zh-Hans, en-US]` | 0.10s | `iPhone 17 发布会` |
| ✅ | `[zh-Hans]` | 0.10s | `iPhone 17 发布会` |
| ✅ | `auto-detect + [zh-Hans, en-US]` | 0.09s | `iPhone 17 发布会` |
| ❌ | `auto-detect, CPU only` | 0.07s | `¡Phone 17 1₴` |
| ❌ | `auto-detect, GPU only` | 0.08s | `¡Phone 17 1₴` |
| ❌ | `auto-detect, Neural Engine only` | 0.09s | `¡Phone 17 1₴` |
| ❌ | `[en-US, zh-Hans], fast` | 0.01s | `iPhone 17` |

#### macOS 系统更新 (28pt)

| | Configuration | Time | Result |
|---|---|---|---|
| ✅ | `auto-detect` | 0.08s | `macOS 系统更新` |
| ❌ | `default (no languages set)` | 0.08s | `macOS AREN` |
| ❌ | `[en-US, zh-Hans]` | 0.07s | `macOS AREN` |
| ✅ | `[zh-Hans, en-US]` | 0.11s | `macOS 系统更新` |
| ✅ | `[zh-Hans]` | 0.11s | `macOS 系统更新` |
| ✅ | `auto-detect + [zh-Hans, en-US]` | 0.09s | `macOS 系统更新` |
| ✅ | `auto-detect, CPU only` | 0.07s | `macOS 系统更新` |
| ✅ | `auto-detect, GPU only` | 0.07s | `macOS 系统更新` |
| ✅ | `auto-detect, Neural Engine only` | 0.07s | `macOS 系统更新` |
| ❌ | `[en-US, zh-Hans], fast` | 0.01s | `macos ¥1*4` |

#### macOS 系统更新 (48pt)

| | Configuration | Time | Result |
|---|---|---|---|
| ❌ | `auto-detect` | 0.08s | `macoS 系统更新` |
| ❌ | `default (no languages set)` | 0.07s | `(empty)` |
| ❌ | `[en-US, zh-Hans]` | 0.06s | `(empty)` |
| ❌ | `[zh-Hans, en-US]` | 0.07s | `macoS 系统更新` |
| ❌ | `[zh-Hans]` | 0.08s | `macoS 系统更新` |
| ❌ | `auto-detect + [zh-Hans, en-US]` | 0.09s | `macoS 系统更新` |
| ❌ | `auto-detect, CPU only` | 0.08s | `macoS 系统更新` |
| ❌ | `auto-detect, GPU only` | 0.08s | `macoS 系统更新` |
| ❌ | `auto-detect, Neural Engine only` | 0.08s | `macoS 系统更新` |
| ❌ | `[en-US, zh-Hans], fast` | 0.01s | `macos .*.**,￿*` |

#### 你好 Hello World (28pt)

| | Configuration | Time | Result |
|---|---|---|---|
| ❌ | `auto-detect` | 0.06s | `1527 Hello World` |
| ❌ | `default (no languages set)` | 0.06s | `1527 Hello World` |
| ❌ | `[en-US, zh-Hans]` | 0.04s | `1527 Hello World` |
| ✅ | `[zh-Hans, en-US]` | 0.05s | `你好 Hello World` |
| ✅ | `[zh-Hans]` | 0.05s | `你好 Hello World` |
| ✅ | `auto-detect + [zh-Hans, en-US]` | 0.05s | `你好 Hello World` |
| ❌ | `auto-detect, CPU only` | 0.04s | `1527 Hello World` |
| ❌ | `auto-detect, GPU only` | 0.03s | `1527 Hello World` |
| ❌ | `auto-detect, Neural Engine only` | 0.03s | `1527 Hello World` |
| ❌ | `[en-US, zh-Hans], fast` | 0.01s | `IiJ,11 Hello World` |

#### 你好 Hello World (48pt)

| | Configuration | Time | Result |
|---|---|---|---|
| ❌ | `auto-detect` | 0.07s | `15$7 Hello World` |
| ❌ | `default (no languages set)` | 0.06s | `15$7 Hello World` |
| ❌ | `[en-US, zh-Hans]` | 0.06s | `15$7 Hello World` |
| ✅ | `[zh-Hans, en-US]` | 0.08s | `你好 Hello World` |
| ✅ | `[zh-Hans]` | 0.07s | `你好 Hello World` |
| ✅ | `auto-detect + [zh-Hans, en-US]` | 0.07s | `你好 Hello World` |
| ❌ | `auto-detect, CPU only` | 0.06s | `15$7 Hello World` |
| ❌ | `auto-detect, GPU only` | 0.06s | `15$7 Hello World` |
| ❌ | `auto-detect, Neural Engine only` | 0.06s | `15$7 Hello World` |
| ❌ | `[en-US, zh-Hans], fast` | 0.01s | `IiJ,11 Hello World` |

#### Open Settings 打开设置 (28pt)

| | Configuration | Time | Result |
|---|---|---|---|
| ❌ | `auto-detect` | 0.06s | `Open Settings FiE` |
| ❌ | `default (no languages set)` | 0.05s | `Open Settings FiE` |
| ❌ | `[en-US, zh-Hans]` | 0.06s | `Open Settings FiE` |
| ✅ | `[zh-Hans, en-US]` | 0.08s | `Open Settings 打开设置` |
| ✅ | `[zh-Hans]` | 0.07s | `Open Settings 打开设置` |
| ✅ | `auto-detect + [zh-Hans, en-US]` | 0.08s | `Open Settings 打开设置` |
| ❌ | `auto-detect, CPU only` | 0.06s | `Open Settings FiE` |
| ❌ | `auto-detect, GPU only` | 0.06s | `Open Settings FiE` |
| ❌ | `auto-detect, Neural Engine only` | 0.06s | `Open Settings FiE` |
| ❌ | `[en-US, zh-Hans], fast` | 0.01s | `Open Settings *JFFi` |

#### Open Settings 打开设置 (48pt)

| | Configuration | Time | Result |
|---|---|---|---|
| ❌ | `auto-detect` | 0.08s | `Open Settings $JHiE` |
| ❌ | `default (no languages set)` | 0.12s | `Open Settings $JHiE` |
| ❌ | `[en-US, zh-Hans]` | 0.09s | `Open Settings $JHiE` |
| ✅ | `[zh-Hans, en-US]` | 0.17s | `Open Settings 打开设置` |
| ✅ | `[zh-Hans]` | 0.11s | `Open Settings 打开设置` |
| ✅ | `auto-detect + [zh-Hans, en-US]` | 0.12s | `Open Settings 打开设置` |
| ❌ | `auto-detect, CPU only` | 0.10s | `Open Settings $JHiE` |
| ❌ | `auto-detect, GPU only` | 0.09s | `Open Settings $JHiE` |
| ❌ | `auto-detect, Neural Engine only` | 0.09s | `Open Settings $JHiE` |
| ❌ | `[en-US, zh-Hans], fast` | 0.01s | `Open Settings *JfFi` |

#### 今天天气很好，我们一起去公园散步吧。 (28pt)

| | Configuration | Time | Result |
|---|---|---|---|
| ✅ | `auto-detect` | 0.10s | `今天天气很好，我们一起去公园散步吧。` |
| ❌ | `default (no languages set)` | 0.08s | `(empty)` |
| ❌ | `[en-US, zh-Hans]` | 0.07s | `(empty)` |
| ✅ | `[zh-Hans, en-US]` | 0.10s | `今天天气很好，我们一起去公园散步吧。` |
| ✅ | `[zh-Hans]` | 0.09s | `今天天气很好，我们一起去公园散步吧。` |
| ✅ | `auto-detect + [zh-Hans, en-US]` | 0.09s | `今天天气很好，我们一起去公园散步吧。` |
| ✅ | `auto-detect, CPU only` | 0.08s | `今天天气很好，我们一起去公园散步吧。` |
| ✅ | `auto-detect, GPU only` | 0.08s | `今天天气很好，我们一起去公园散步吧。` |
| ✅ | `auto-detect, Neural Engine only` | 0.09s | `今天天气很好，我们一起去公园散步吧。` |
| ❌ | `[en-US, zh-Hans], fast` | 0.01s | `(empty)` |

#### 今天天气很好，我们一起去公园散步吧。 (48pt)

| | Configuration | Time | Result |
|---|---|---|---|
| ✅ | `auto-detect` | 0.10s | `今天天气很好，我们一起去公园散步吧。` |
| ❌ | `default (no languages set)` | 0.08s | `(empty)` |
| ❌ | `[en-US, zh-Hans]` | 0.07s | `(empty)` |
| ✅ | `[zh-Hans, en-US]` | 0.12s | `今天天气很好，我们一起去公园散步吧。` |
| ✅ | `[zh-Hans]` | 0.11s | `今天天气很好，我们一起去公园散步吧。` |
| ✅ | `auto-detect + [zh-Hans, en-US]` | 0.11s | `今天天气很好，我们一起去公园散步吧。` |
| ✅ | `auto-detect, CPU only` | 0.10s | `今天天气很好，我们一起去公园散步吧。` |
| ✅ | `auto-detect, GPU only` | 0.10s | `今天天气很好，我们一起去公园散步吧。` |
| ✅ | `auto-detect, Neural Engine only` | 0.09s | `今天天气很好，我们一起去公园散步吧。` |
| ❌ | `[en-US, zh-Hans], fast` | 0.01s | `(empty)` |

### Summary

✅ means the result has the same characters as the input (spaces are not counted).

| Configuration | Passed |
|---|---|
| auto-detect | 4/14 |
| default (no languages set) | 0/14 |
| [en-US, zh-Hans] | 0/14 |
| [zh-Hans, en-US] | 13/14 |
| [zh-Hans] | 13/14 |
| auto-detect + [zh-Hans, en-US] | 13/14 |
| auto-detect, CPU only | 4/14 |
| auto-detect, GPU only | 4/14 |
| auto-detect, Neural Engine only | 4/14 |
| [en-US, zh-Hans], fast | 0/14 |
