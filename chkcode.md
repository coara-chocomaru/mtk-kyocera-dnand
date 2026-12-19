# chkcodeについて

## 概要

mediatekのkyocera端末では、**`chkcode`
パーティションに限り、端末がロック状態（locked）でも書き込みが許可されています。**

また、`chkcode` の先頭に `LOOTBFCK`
を書き込んだ場合は、その他のパーティションについても書き込みが可能になります。
- 端末の仕様により許可範囲は異なります。
  
## 書き込み方法

`fastboot` から書き込めます。

``` bash
fastboot flash chkcode <ファイル名>
```

## chkcode イメージ
- [パッチ済み chkcode.img](https://github.com/coara-chocomaru/mtk-kyocera-dnand/raw/refs/heads/main/chkcode.img)
- [オリジナル chkcode.img](https://github.com/coara-chocomaru/mtk-kyocera-dnand/raw/refs/heads/main/orig_chkcode.img)

## unlockする場合
```
パッチ済みchkcodeを焼いてから
fastboot reboot bootloader
以下のファイルをダウンロード
```

- [config.img](https://github.com/coara-chocomaru/mtk-kyocera-dnand/raw/refs/heads/main/config.img)
- [frp](https://github.com/coara-chocomaru/mtk-kyocera-dnand/raw/refs/heads/main/frp)

```
端末の仕様に合ったファイルを使用します
getpropなどで
ro.frp.pstを確認してからconifgかfrpを確認
fastboot flash frpまたはconfigにflashします。
```

``` bash
次に
fastboot reboot bootloader
↓
fastboot flashing unlock
または
fastboot oem unlock-go
```

- ※端末にOEMアンロックのトグルが無い端末用です。


## 注意事項

-   必要な作業を終えたら、基本的にオリジナルの
    `chkcode.img` に書き戻してください。
-   パッチ済みの状態を維持すると、端末が **fastboot 固定**
    になります。

