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
-　もしも追加するなら下記
| 追加位置-Area 0内 | `0x20028` |

LKは基本的にArea 0とArea 1を両方検査して読み込みます。

## チェックサム

- ENV Area のデータ領域を1バイトずつ加算する方式でlkは確認しています。
- 0と1は別々

## META起動のpara経路について

`reboot_meta_flag=meta` だけではMETA modeへは移行できません

paraからmetaに移行する際もdnandの値が必要なので……
結果的に無意味()

| 項目 | 値 |
|---|---|
| キー | `kcforcemetaflag` |
| DNAND相対offset | `0x240` |
| 長さ | 15 bytes |
| 必要な値 | `kcforcemetaflag` |

条件を満たしてMETA要求が処理されると、要求は一回限りの設定として消費され、`reboot_meta_flag` は `0` に戻されます。
