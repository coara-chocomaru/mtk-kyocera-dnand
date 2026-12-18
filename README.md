# MediaTek / Kyocera DNAND

## モードについて簡易的())

[mode.md](./mode.md) 

# chkcodeについて簡易的な説明
[chkcode.md](./chkcode.md) 

# 一般的なmtkのmode切り替え用tool

[mtk_preloader_modes.py](https://github.com/coara-chocomaru/mtk-preloader-mode)
- meta or factoryがオススメです。


# META用簡易tool
[MTK META FileOperation Tool](https://github.com/coara-chocomaru/mtk-fileoperation-tool).
- factory modeでadbが使えない場合はこのtoolでfs pullなどでdumpしてみてください。


# パッチ済みdnad

パッチ済みの `dnand.img` をダウンロードして端末にfastbootか脆弱性などで書き込むことが出来れば、**Factory Mode** と **META Mode** に入れるようになります。

- [パッチ済み dnand.img](https://github.com/coara-chocomaru/mtk-kyocera-dnand/raw/refs/heads/main/dnand.img)

## DNAND

詳しくは [DNAND.md](./DNAND.md) を参照してください。

## para

[para.md](./para.md) にまとめています。実用性は限定的なため、必要に応じて確認してください。
