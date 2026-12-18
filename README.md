# S6TM Detect Carrier 1

*2026-07-22 - 2026-07-30*

Carrier board 1 for the detect series

## IC List

- ESP32-S3FH4R2 (Main MCU)
- LDL212 (MCU 3v3 LDO)
- MS5607 (Pressure sensor)
- SN65HVD230DR (CAN transceiver)
- WS2812B (RGB addressable led)
- HTU21D (Temperature and humidity)

## Related repositories

- [Galacs/s6tm-detect-air-1](https://github.com/Galacs/s6tm-detect-air-1) (S6TM detect board)
- [Galacs/s6tm-detect-cb-2](https://github.com/Galacs/s6tm-detect-cb-2) (S6TM detect board)

## Top preview

![Board top preview](docs/preview_top.png)

## Preview 3d render

![Board 3D preview](docs/preview_iso.png)

![Board bottom preview](docs/preview_bottom.png)

![Board render](docs/render_1.png)

## Pin definitions

```c
#define I2C_SDA_PIN 39
#define I2C_SCL_PIN 38

#define CAN_TX_PIN 5
#define CAN_RX_PIN 6

#define SD_DAT0_PIN 47
#define SD_DAT1_PIN 48
#define SD_DAT2_PIN 36
#define SD_DAT3_PIN 35
#define SD_CLK_PIN 33
#define SD_CMD_PIN 34

#define PM_RX_PIN 8
#define PM_TX_PIN 7
#define PM_CS_PIN 13

#define RGB_PIN 12
#define BTN_PIN 21

#define SPI_MOSI_PIN 17
#define TFT_CS_PIN 13
#define TFT_DC_PIN 14
#define TFT_RESET_PIN 18
```
