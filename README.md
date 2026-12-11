# Keyball Series

![Keyball61](./keyball61/doc/rev1/images/kb61_001.jpg)

Keyball series is keyboard family which have 100% track ball.

Keyboards in the family are:

* Available
    * Keyball39: split + 39 keys + a track ball
    * Keyball44: split + 44 keys + a track ball
    * Keyball61: split + 61 keys + a track ball
    * Keyball+ : split + 38 or 39 keys + a track ball
* Unavailable
    * Keyball46 (first one!)
    * One47

## Where to Buy

|Keyboard   |Shirogane Lab / 白銀ラボ                                   |Yushakobo / 遊舎工房                       |
|-----------|-------------------------------------------|-----------------------------------------------------------|
|Keyball39  |<https://shiroganelab.com/products/keyball39> |<https://shop.yushakobo.jp/products/5357>  |
|Keyball44  |<https://shiroganelab.com/products/keyball44> |<https://shop.yushakobo.jp/products/8337>  |
|Keyball61  |<https://shiroganelab.com/products/keyball61> |<https://shop.yushakobo.jp/products/5358>  |
|Keyball+  |<https://shiroganelab.com/products/keyball-plus> |<https://shop.yushakobo.jp/products/18543>  |

## Build Guide

*   Keyball39:
    [English/英語](/keyball39/doc/rev1/buildguide_en.md),
    [日本語/Japanese](./keyball39/doc/rev1/buildguide_jp.md)
*   Keyball44:
    [English/英語](./keyball44/doc/rev1/buildguide_en.md),
    [日本語/Japanese](./keyball44/doc/rev1/buildguide_jp.md)
*   Keyball61:
    [English/英語](./keyball61/doc/rev1/buildguide_en.md),
    [日本語/Japanese](./keyball61/doc/rev1/buildguide_jp.md)
*   Keyball+:
    [English/英語](./keyballplus/doc/rev1/buildguide_en.md),
    [日本語/Japanese](./keyballplus/doc/rev1/buildguide_jp.md)
    
## Firmware

See [document for firmware source code](./qmk_firmware/keyboards/keyball/readme.md).

### Pre-compiled Firmwares

(TO BE DOCUMENTED)

## Build own firmware
1. Files are change.
```
qmk_firmware/keyboards/keyball/keyball39/keymaps/zen
```
2. run `make build`.
```
task build
```
3. open pro micro web updater
```
https://sekigon-gonnoc.github.io/promicro-web-updater/index.html
```
4. selected file → qmk/keyball_keyball39_zen.hex
5. left keyboard only connect → reset button double tap
6. flash on pro micro web updater  
Verify OK display is done.  
right keyboard same process.  

