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
- [chkcode.md](./chkcode.md)
- chkcodeを焼いてからfastboot reboot bootloader
- fastboot flash dnand ファイル名 で書き込めます。
- [パッチ済み dnand.img](https://github.com/coara-chocomaru/mtk-kyocera-dnand/raw/refs/heads/main/dnand.img)
- パッチ済みdnandを書き込んだら以下のtoolでFACTORY modeに移行することが可能です。
- [mtk_preloader_modes.py](https://github.com/coara-chocomaru/mtk-preloader-mode)
- kyocera-factoryは基本的に以下の状態です
- adb root使用可能
- selinux無効状態
