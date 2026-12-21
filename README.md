# ptbsare-havoice-lvgl

把 [chrisdunnname/esphome-s3-box-3-lvgl](https://github.com/chrisdunnname/esphome-s3-box-3-lvgl)（ESP32-S3-Box-3 的 LVGL 语音助手固件）移植到自定义硬件 **ptbsare-havoice**（3.95" 480×480 ST7701S + FT6336U 触摸 + ES8311/ES7210 音频）的配置。

## 硬件差异与适配

| 项目 | 原仓库 (S3-Box-3) | 本机 (ptbsare-havoice) |
|---|---|---|
| 屏幕 | ILI9341 320×240 SPI (`mipi_spi`) | ST7701S 480×480 RGB666（官方 `mipi_rgb`，CUSTOM 机型 + 原厂初始化序列） |
| 触摸 | GT911 (I2C 0x5D) | FT6336U (`ft63x6`) |
| 音频 | ES8311 + ES7210 | **相同**（同款 codec） |
| I2S | LRCLK45/BCLK17/MCLK2/DIN16/DOUT15 | LRCLK42/BCLK41/MCLK40/DIN2/DOUT1 |
| I2C | SDA8/SCL18 | SDA5/SCL4 |
| 背光 | GPIO47 | GPIO13 |
| 显示 SPI（初始化用） | CLK7/MOSI6 | CLK38/MOSI39 |
| PSRAM | octal 80MHz 8MB | 相同 |
| 温湿度 / 雷达 / 电池 | AHT20 / AT581X / ADC | **无**（sensordock 包已移除） |
| 物理按键 | 3 个 GPIO + GT911 红圈 | **无**（仅触摸） |

## 关键改动

1. **显示**：`mipi_rgb` + `model: CUSTOM`
   - `pixel_mode: 18bit`、`color_order: RGB`、`pclk 16MHz`、hsync 10/10/20、vsync 10/10/10
   - 保留原厂 xiaozhi `lichuang-dev` 的 ST7701S 专有初始化序列（通用项由驱动自动补）
2. **音频**：`full_duplex: true`，全链路 48000Hz/16bit
   - ES7210 驱动只支持 16000/44100/48000/64000（内部系数表要求 `mclk = rate×256`），**24000 不可用**
   - 唤醒词/语音助手用 `resampler` 麦克风降到 16000
3. **字体**：改用中文 TTF `cangerjinkai.ttf` + `fonts/zh.yaml` 的常用字表（3125 字形），替换原仓库纯英文字体
4. **唤醒词**：模型从 7 个精简为 2 个（`alexa` + `stop`），降低内存占用
5. **API**：`max_connections: 8`（默认 5 容易被残留连接占满，表现为"连上就断"）
6. **OTA**：沿用旧固件的密码，删除空的 `ota: encryption:`，与旧固件兼容
7. **web_server**：开启，独立任务，主循环异常时仍可读日志（`/events`）
8. **logger**：`hardware_uart: UART0`（CH340 调试口）

## 状态

- ✅ 编译 / OTA / 启动 / WiFi / API / web_server 正常
- ✅ 显示、触摸、LVGL、音频 codec 初始化成功
- ⚠️ **UI 布局仍按 320×240 设计**，映射到 480×480 需要逐页微调
  （已改 `page_content_height: 300`、`image_resize: 318x238`）
- ⚠️ 原仓库依赖的温湿度/雷达/电池/物理按键功能已移除，相关页面无数据

## 使用

```bash
# 编译并 OTA
esphome run ptbsare-havoice-lvgl.yaml
```

需要自行创建 `secrets.yaml`：

```yaml
wifi_ssid: "你的SSID"
wifi_password: "你的密码"
wifi_qr: "WIFI:T:WPA;S:你的SSID;P:你的密码;;"
```

## 致谢

基于 [chrisdunnname/esphome-s3-box-3-lvgl](https://github.com/chrisdunnname/esphome-s3-box-3-lvgl)。
