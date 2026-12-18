# chkcode → DNAND → FACTORY mode

1.  **パッチ済み chkcode を書き込む**

    ``` bash
    fastboot flash chkcode chkcode.img
    ```

2.  **Bootloader を再起動する**

    ``` bash
    fastboot reboot bootloader
    ```

3.  **DNAND を書き込む**

    ``` bash
    fastboot flash dnand dnand.img
    ```

4.  **オリジナル chkcode に戻す**

    ``` bash
    fastboot flash chkcode orig_chkcode.img
    ```

5.  **FACTORY mode に切り替える**

    端末の電源を完全に切り、Preloader 接続待ちの状態で実行します。

    ``` bash
    python3 mtk_preloader_modes.py --mode factory
    ```

6.  **接続を確認する**

    ``` bash
    adb devices
    ```
