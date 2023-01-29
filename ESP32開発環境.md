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
* シリアル接続確認

## VSCode設定
* Node.js
  > https://nodejs.org/en/download/  
* 拡張機能pymakrインストール
* micropython プロジェクトマネジメントインストール
  > https://visualstudio.microsoft.com/ja/visual-cpp-build-tools/  
  > pip install micropy-cli
  > micropy stubs search esp32  
  > micropy stubs add esp32-micropython-1.15.0  

## プロジェクト作成
* 作業したいディレクトリへ移動しプロジェクト作成
  > micropy init  
  > すべて選択
* VSCodeで開く
  > pymakr.confのaddressをCOM1など変更



## 参考サイト
* https://kokensha.xyz/electronics/try-micropython-on-esp32/
* https://zenn.dev/nnabeyang/articles/3c8d6783f75190