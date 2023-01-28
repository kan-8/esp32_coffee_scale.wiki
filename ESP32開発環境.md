開発言語：micropython
IDE：VSCode

## micropython設定
* ドライバインストール
> https://jp.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads
> silabser.infを右クリックしてインストール
* ボード接続してCOM番号確認
* バイナリダウンロード
> https://micropython.org/download/esp32/
> [v1.19.1 (2022-06-18) .bin](https://micropython.org/resources/firmware/esp32-20220618-v1.19.1.bin)
* ESPtool インストール
> pip install esptool
* フラッシュ削除
> esptool.py --port COM0 erase_flash
* FWインストール
> esptool.py --chip esp32 --port COM3 write_flash -z 0x1000 D:\esp32-20220618-v1.19.1.bin


## 参考サイト
* https://kokensha.xyz/electronics/try-micropython-on-esp32/