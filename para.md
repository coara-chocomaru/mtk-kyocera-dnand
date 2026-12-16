# paraについて
- paraからの経路には以下の値が使われます。
```ini
reboot_meta_flag=meta
```

## 保存場所

| 項目 | 値 |
|---|---:|
| paraサイズ | 512 KiB |
| ENV Area 0 | `0x20000` ～ `0x23FFF` |
| ENV Area 1 | `0x24000` ～ `0x27FFF` |

LKは基本的にArea 0とArea 1を両方検査して読み込みます。

## META起動のpara経路について

`reboot_meta_flag=meta` だけではMETA modeへは移行できません

paraからmetaに移行する際もdnandの値が必要なので……
結果的に無意味()

| 項目 | 値 |
|---|---|
| キー | `kcfactorymodeflag` |
| DNAND相対offset | `0x220` |
| 長さ | 17 bytes |
| 必要な値 | `kcfactorymodeflag` |

条件を満たしてMETA要求が処理されると、要求は一回限りの設定として消費され、`reboot_meta_flag` は `0` に戻されます。
