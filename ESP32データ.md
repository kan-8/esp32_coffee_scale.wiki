## pin配置
![](https://www.mischianti.org/wp-content/uploads/2020/11/ESP32-DOIT-DEV-KIT-v1-pinout-mischianti.png)

## wifi
```python
import network
def do_connect():
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    if not wlan.isconnected():
        print('connecting to network...')
        wlan.connect('ssid','password')
    if wlan.isconnected():
        print(wlan.ifconfig())
```

## OLED
OLEDコントローラーはSSD1306  
 * micropythonのgithubからAPIを取得
  > https://github.com/micropython/micropython-esp32/blob/esp32/drivers/display/ssd1306.py
 * そのままではフォントが固定なのでGUIサンプルから制御ライブラリを取得
  > https://github.com/peterhinch/micropython-micro-gui/blob/main/gui/core/writer.py  
  > https://github.com/peterhinch/micropython-micro-gui/blob/main/gui/fonts/arial10.py  
  > https://github.com/peterhinch/micropython-micro-gui/blob/main/gui/fonts/courier20.py
 * 制御プログラム
```python
from machine import Pin, I2C 
import ssd1306
from writer import Writer
import arial10
i2c = I2C(scl=Pin(22), sda=Pin(21))
display = ssd1306.SSD1306_I2C(hsize, vsize, i2c)
wri = Writer(display, arial10, verbose=False)

Writer.set_textpos(display, 16, 0)
wri.printstring(text)
display.show()
```

## ロードセル
ロードセル用ADC＋アンプ HX711を使う  →  [amazon](https://www.amazon.co.jp/gp/product/B014VVPYUE/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)  
5V前提の実装になっているので、ESP32と同じ3.3Vで動作できるようにする  →  [データシート](https://cdn.sparkfun.com/datasheets/Sensors/ForceFlex/hx711_english.pdf)  
 * 電源電圧をESP32と同じにするが、VAVDDが電源電圧より100mV低くしないといけない
> Power Supply Options
> Digital power supply (DVDD) should be the
> same power supply as the MCU power supply.
> When using internal analog supply regulator,
> the dropout voltage of the regulator depends on
> the external transistor used. The output voltage is
> equal to VAVDD=VBG*(R1+R2)/ R2 (Fig. 1). This
> voltage should be designed with a minimum of
> 100mV below VSUP voltage. 
 * VBG=1.25V固定、基盤の抵抗を見るとR1=20k(203)、R2=8.2k(822)なのでR1の抵抗の上から並列で30k(303)をつけてR1=12kにする
  > 変更前VAVDD = 1.25 * (20k+8.2k) / 8.2k = 4.29V  
  > 変更後VAVDD = 1.25 * (12k+8.2k) / 8.2k = 3.07V  
 * VAVDD=VBG*(R1+R2)/ R1となってるデータシートもある？こちらだと変えなくてもよいが多分データシートが間違い
  > 変更前VAVDD = 1.25 * (20k+8.2k) / 20k = 1.76V  

<img src="https://user-images.githubusercontent.com/92978713/215314837-b2001438-bdef-47d3-8359-d410194aeebf.jpg" width="300">
<img src="https://user-images.githubusercontent.com/92978713/215314846-27b416ee-50d6-4c83-ad98-938c09f4ce88.jpg" width="300">
<img src="https://user-images.githubusercontent.com/92978713/215314857-147a8605-b084-46d9-8d8e-6f8666297ddc.jpg" width="300">

