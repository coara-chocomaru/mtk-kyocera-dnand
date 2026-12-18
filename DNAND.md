# DNAND Flags

| Flag | 文字のbyte数 | dnandバイナリ offset |
|---|---:|---|
| `kcfactoryflag` | `13byte`| `0x200` |
| `kcfactorymodeflag` | `17byte` | `0x220` |
| `kcforcefactoryflag` | `18byte` | `0x240` |
| `kcforcemetaflag` | `15byte` | `0x240` |
| `bside` | `5byte` | `0x240` |

- ※bsideはmetaやfactory封印フラグです。(デフォルトはこれが有効です)
- `kcforcefactoryflag` と `kcforcemetaflag` は、どちらも絶対 `0x240` を使用します。
- kcforcemetaflagとbsideはあまり意味は無いので基本的にはそれ以外の3個が役に立ちます。

# 未アンロックでのDNANDの書き込み手順
- [chkcode.md](./chkcode.md)を読んで理解
- 次に、下記を読んで試して下さい。
- [Tutorial.md](./Tutorial.md)
