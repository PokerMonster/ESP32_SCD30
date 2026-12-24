# ESP32 + SCD30：Mac 烧录与使用指南

整理日期：2026-12-24

适用场景：使用 Mac 为 ESP32 烧录 ESPHome，通过浏览器查看 CO₂、温度和湿度，无需 Home Assistant。

## 1. 本次设备与运行状态

| 项目 | 本次记录 |
| --- | --- |
| 开发板模块标记 | ESP32-WROOM-32D |
| 烧录识别芯片 | ESP32-D0WD-V3，revision v3.0 |
| Flash | 自动检测为 4 MB |
| USB 转串口 | CP2102 |
| Mac 串口 | `/dev/cu.usbserial-0001`，重新插拔后应以实际名称为准 |
| ESPHome | 2026.12.2 |
| esptool | 5.7.0 |
| 传感器 | SCD30，I²C 地址 `0x61` |
| 设备名称 | `wireless-air-quality-sensor` |
| 截图中的 IP | `192.168.188.110`，DHCP 地址可能改变 |

最终日志已经显示设备连接 Wi-Fi，并读到 CO₂ 约 587–646 ppm、温度约 29.5–29.9 °C、湿度约 72–73%。这些只是当时的读数，不是测量精度验证。首次出现的 CO₂ 为 0 的读数不应当作有效环境测量值。

先前失败发生在上传阶段，之后的运行截图证明已有固件成功运行；现有记录没有确认究竟是哪一项操作解决了上传问题。

## 2. 原理与接线

ESPHome 将 YAML 配置编译成固件，再通过 USB 写入 ESP32。YAML 不是直接复制到开发板的程序文件。首次安装使用 USB，后续可通过 Wi-Fi OTA 更新。

ESP32 本身不具备 CO₂、温度、湿度测量功能，需要连接 SCD30。

| SCD30 接口 | ESP32 接口 |
| --- | --- |
| SDA | GPIO21，板上标记 `21` |
| SCL | GPIO22，板上标记 `22` |
| GND | GND，共地 |
| 电源 | 按实际 SCD30 模块的供电规格连接 |

接线前断电。不同 SCD30 转接板的供电和电平电路可能不同，不要仅凭名称猜测电源接法；ESP32 GPIO 使用 3.3 V 逻辑。

本指南不包含 GPIO35 电池测量和 GPIO5 状态灯，因为未确认电池分压电路及板载 LED 接线。

## 3. Mac 安装 ESPHome

已安装 Homebrew 时执行：

```bash
brew install esphome
esphome version
```

如果提示 `brew: command not found`，需先安装 Homebrew。若安装失败，应保留完整错误并检查 Mac 芯片架构、系统版本与当前 ESPHome 支持情况，不要混用多个 Python 环境反复安装。

## 4. 建立配置文件

```bash
mkdir -p ~/esphome
cd ~/esphome
nano air-quality.yaml
```

以下是参考配置，不是从设备导出的实际配置。请将所有密码及 Wi-Fi 名称替换为自己的值；使用 2.4 GHz Wi-Fi。

```yaml
esphome:
  name: wireless-air-quality-sensor
  friendly_name: Air Quality Sensor

esp32:
  board: esp32dev

logger:

ota:
  - platform: esphome
    password: "ChangeThisOTAPassword"

wifi:
  ssid: "你的WiFi名称"
  password: "你的WiFi密码"
  ap:
    ssid: "Air-Quality-Fallback"
    password: "ChangeThisAPPassword"

captive_portal:

web_server:
  port: 80
  auth:
    username: admin
    password: "ChangeThisWebPassword"

i2c:
  sda: GPIO21
  scl: GPIO22
  scan: true
  id: bus_a

sensor:
  - platform: scd30
    co2:
      name: "CO2"
      accuracy_decimals: 1
    temperature:
      name: "Temperature"
      accuracy_decimals: 2
    humidity:
      name: "Humidity"
      accuracy_decimals: 1
    address: 0x61
    i2c_id: bus_a
    update_interval: 120s
```

在 nano 中按 **Control + O → Enter** 保存，按 **Control + X** 退出。

说明：

- `web_server` 提供浏览器查看页面。
- 此配置没有 `api:`，不依赖 Home Assistant。USB 日志仍可使用。
- `ota` 密码、网页密码和备用热点密码各自用于不同功能。
- `update_interval: 120s` 表示约每 120 秒更新一次读数。
- 原示例的 `temperature_offset: 1.5 °C` 未保留，避免套用他人设备的温度补偿；有对照测量后再调整。
- 原配置将 `platform: ESP32` 和 `board` 放在 `esphome:` 中，是旧式写法；这里使用独立 `esp32:` 区块。

## 5. 检查、编译与 USB 上传

### 5.1 检查与编译

```bash
cd ~/esphome
esphome config air-quality.yaml
esphome compile air-quality.yaml
```

成功标志：

```text
INFO Successfully compiled program.
```

首次编译需要下载依赖，耗时可能较长。编译成功不代表固件已经写入设备。

### 5.2 查看串口

使用可传输数据的 Micro-USB 线连接 ESP32 与 Mac：

```bash
ls /dev/cu.*
```

本次使用 `/dev/cu.usbserial-0001`。如实际名称不同，替换后续命令中的串口名。

### 5.3 以低速上传

```bash
esphome upload air-quality.yaml --device /dev/cu.usbserial-0001 --upload_speed 115200
```

此命令上传最近一次编译结果。若刚修改 YAML，请先重新编译。需要一次完成编译、上传及日志查看时，可用：

```bash
esphome run air-quality.yaml --device /dev/cu.usbserial-0001 --upload_speed 115200
```

首次烧录选择 USB 串口；菜单中的 OTA 选项本身不代表设备已经在线或已经具备可用固件。

## 6. 重新编译

怀疑旧编译产物有问题时：

```bash
cd ~/esphome
esphome clean air-quality.yaml
esphome config air-quality.yaml
esphome compile air-quality.yaml
```

`clean` 清除生成的编译文件，保留 YAML 配置。编译通过后再执行上传。

如果错误是 `Lost connection`、串口 `Invalid argument` 或下载模式错误，重新编译通常不能解决底层连接问题。

## 7. 本次上传错误与排查

| 日志 | 含义及处理方向 |
| --- | --- |
| `Successfully compiled program` | 编译成功 |
| `Stub flasher running` | 已与芯片通信并运行烧录辅助程序，不代表写入完成 |
| `Writing ... 2.8%` 后 `Lost connection` | 写入途中通信中断，检查 USB 线、接口、转接器、供电及驱动 |
| `(22, 'Invalid argument')` | 串口操作异常；仅凭此行无法确定具体驱动或硬件原因 |
| `Wrong boot mode detected (0x13)` | 本次连接时没有进入下载模式，需要检查复位或手动进入下载模式 |

本次先在 460800 上传时失败；改为 115200 后曾写入至 2.8%，随后断线，自动重试又遇到下载模式错误。不能只把所有错误归为波特率过高。

### 7.1 先排除 USB 与外接电路影响

1. 结束旧命令，关闭其他串口监视器及浏览器烧录连接。
2. 断电后暂时移除传感器和其他外接接线，仅连接 ESP32。
3. 更换确认支持数据传输的 Micro-USB 线。
4. 尽量避开 USB Hub，需要转接头时只保留必要的转接头。
5. 重新插拔后确认串口名称，再以 115200 上传。

仍不稳定时，可用更低速率诊断：

```bash
esphome upload air-quality.yaml --device /dev/cu.usbserial-0001 --upload_speed 57600
```

### 7.2 手动进入下载模式

1. USB 保持连接，按住 **BOOT**。
2. 按一下 **EN**，然后松开 EN。
3. 等约 1 秒，松开 BOOT。
4. 执行上传命令。

如果再次卡在 `Connecting...`，按住 BOOT，再短按 EN，看到开始写入后松开 BOOT。上传程序可能执行自动复位，因此上传前手动进入模式并不保证整个过程一直保留该模式。

BOOT/EN 用于解决进入下载模式的问题，不是写入中途断线的通用解决办法。

### 7.3 独立运行 esptool 获取更详细错误

确认没有其他程序占用串口，使用已经编译出的工厂镜像：

```bash
esptool --before default-reset --after hard-reset --baud 115200 --port /dev/cu.usbserial-0001 --chip esp32 write-flash -z --flash-size detect 0x0 /Users/loki/esphome/.esphome/build/wireless-air-quality-sensor/build/firmware.factory.bin
```

这是本次日志给出的文件路径；更换设备名称或构建环境后，以新日志为准。如果提示 `esptool: command not found`，说明当前终端未找到独立命令，不代表固件或开发板故障。

若持续失败，保留完整错误，并记录 macOS 版本、Mac 芯片类型、是否经过 Hub，以及断线是否总发生在相近位置，再判断是否需要检查 CP2102 驱动。不要一开始就反复全片擦除。

## 8. 拔线后重新连接日志

ESP32 重新插回 Mac 后，旧日志窗口可能不会自动恢复。按 **Control + C** 退出旧进程，再执行：

```bash
cd ~/esphome
esphome logs air-quality.yaml --device /dev/cu.usbserial-0001
```

如果找不到设备：

```bash
ls /dev/cu.*
```

使用实际串口名称重试。此操作只读取日志，不需要重新编译或烧录。按 Control + C 停止日志不会停止 ESP32 上的程序。

## 9. 不接 Mac，通过网页查看

给 ESP32 接 USB 电源后，设备自动启动并连接保存的 Wi-Fi。手机或电脑在同一局域网中打开：

- [http://192.168.188.110](http://192.168.188.110)
- 或尝试 [http://wireless-air-quality-sensor.local](http://wireless-air-quality-sensor.local)

使用 YAML 中 `web_server.auth` 设置的账号和密码登录。

IP 为截图中的地址，重启后可能改变；可在路由器 DHCP 客户端列表查找设备，或通过 USB 日志确认。`.local` 依赖客户端与网络支持 mDNS，不能保证在所有网络可用。

拔掉唯一电源会关机，但固件和 Wi-Fi 配置会保留；重新供电后即可运行，Mac 不必一直开着。

截图中的 `Stream connection closed` 说明某个网页流连接结束，仅凭此信息不能判断 ESP32 的 Wi-Fi 断线。应结合 `wifi` 日志及网页能否刷新判断。

## 10. 后续通过 Wi-Fi 更新固件

设备已经正常运行、OTA 已启用且 Mac 可访问设备时：

```bash
cd ~/esphome
esphome compile air-quality.yaml
esphome upload air-quality.yaml --device 192.168.188.110
```

将 IP 替换为设备当前地址，保留与设备已安装固件一致的 OTA 认证配置。网络上传无需设置串口波特率。

当前示例没有 `api:`，不要将 USB 日志命令简单改成 IP 就假定能获取原生日志；网页查看、OTA 上传与网络日志属于不同功能。

## 11. 常用命令速查

| 目的 | 命令 |
| --- | --- |
| 进入配置目录 | `cd ~/esphome` |
| 查看版本 | `esphome version` |
| 验证配置 | `esphome config air-quality.yaml` |
| 清理编译文件 | `esphome clean air-quality.yaml` |
| 只编译 | `esphome compile air-quality.yaml` |
| 查看串口 | `ls /dev/cu.*` |
| USB 上传 | `esphome upload air-quality.yaml --device /dev/cu.usbserial-0001 --upload_speed 115200` |
| USB 日志 | `esphome logs air-quality.yaml --device /dev/cu.usbserial-0001` |
| OTA 上传 | `esphome upload air-quality.yaml --device 192.168.188.110` |

## 12. 官方参考

- [ESPHome 安装](https://esphome.io/install/)
- [Homebrew ESPHome 软件包](https://formulae.brew.sh/formula/esphome)
- [ESPHome 命令行](https://esphome.io/guides/cli/)
- [ESP32 平台配置](https://esphome.io/components/esp32/)
- [SCD30 传感器](https://esphome.io/components/sensor/scd30/)
- [网页服务器](https://esphome.io/components/web_server/)
- [ESPHome OTA](https://esphome.io/components/ota/esphome/)
- [Espressif esptool 故障排查](https://docs.espressif.com/projects/esptool/en/latest/esp32/troubleshooting.html)

本文基于本次对话、上传日志及运行截图整理；参考配置未在本次文档整理阶段重新编译验证。
