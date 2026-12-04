# rime-middle-han

Middle Chinese input methods for the [Rime](https://rime.im/) input method engine, based on the phonological system of the *Qieyun* 切韻.

This repository is a modified and expanded version of [rime-middle-chinese](https://github.com/biopolyhedron/rime-middle-chinese) by polyhedron (古韻), who designed the romanization, the dictionary, and the three-key scheme, with contributions to the latter by Lely. This version is maintained by Bennett Hon.

## Contents

| File | Description |
|---|---|
| `zyenpheng.dict.yaml` | Dictionary of characters and words with their Middle Chinese readings, shared by both schemes |
| `zyenpheng.schema.yaml` | 中古全拼 *Zyen Pheng*: full-spelling input |
| `triungkoxsampheng.schema.yaml` | 中古三拼 *Triung Kox Sam Pheng*: three-key input. The first key encodes the initial; the second, the division (等), the open/closed distinction (開合) and the main vowel; the third, the coda and tone. |
| `中古三拼方案v2.0.xlsx` | Keyboard layout and specification of the three-key scheme |

## Installation

1. Copy the two schema files and the dictionary into the Rime user folder (`~/Library/Rime` for Squirrel on macOS, `%APPDATA%\Rime` for Weasel on Windows).
2. Add the schemes to `default.custom.yaml`:
   ```yaml
   patch:
     schema_list:
       - schema: triungkoxsampheng
       - schema: zyenpheng
   ```
3. Redeploy Rime. Reverse lookup by Mandarin pinyin requires the `luna_pinyin` scheme, which Rime includes by default.

## Revisions

Changes relative to the original:

- Added the level-tone reading *kren* of 間.
- Adjusted a spelling rule in the three-key scheme (*thr'et* → *thr'ek*), so that 𥛚 and 𣤩 can be entered with three keys.
- Added the rising-tone reading *kiengx* of 竟, after the *Jiyun* 集韻 (舉影切, homophonous with 景), where it is glossed as equivalent to 境 'border'.

## Contact

Corrections and comments are welcome at bennett.hon [at] mail.utoronto.ca. Some apparent errors in the dictionary may reflect differences between editions of the rhyme books, or between interpretations of their *fanqie* 反切 spellings.
