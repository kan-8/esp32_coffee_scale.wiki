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
5V前提の実装になっているので、ESP32と同じ3.3Vで動作できるようにする  
[データシート](https://cdn.sparkfun.com/datasheets/Sensors/ForceFlex/hx711_english.pdf)  
 * 