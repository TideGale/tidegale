# 谭国强

嵌入式软件 · 2027 届 · 湖南科技学院 电子科学与技术

手上有两个嵌入式项目，一个覆盖 Linux 应用与字符驱动，一个基于自制底板加裸机与 FreeRTOS（实时操作系统）。都按能跑、能测、能讲清楚来做，已知限制和工程取舍也直接写在仓库里，不藏。

## 项目

### RK3568 视频采集与推流终端
[仓库](https://github.com/TideGale/rk3568-video-stream) · [发布页](https://github.com/TideGale/rk3568-video-stream/releases/tag/v3.0-driver)

用 V4L2（Linux 视频采集框架）采集、环形缓冲加多线程解耦（v1.0 到 v3.0 演进至 7 条线程）、HTTP MJPEG（动态 JPEG）推流和 framebuffer（帧缓冲）本地预览。实测 15.1fps，排查了七步才确认是摄像头固件锁死的，不是代码的问题。连续跑 32.8 分钟，推流 0 丢帧，393 个采样点内存没涨。

v2.0 到 v2.1 加了语音和播报。ALSA（Linux 音频架构）常开录音，门限 900 才落盘，然后送云端 ASR（语音识别），说「拍一张」就抓帧，问「桌上有什么」就让模型看图回答，最后 TTS（语音合成）念出来。四核 A55 跑不动本地大模型，所以端侧只留数据通路，重计算全放云端。

v3.0 补齐了 Linux 内核驱动与 `epoll`（高并发事件通知机制）联动控制：零飞线自写 `cam_ctrl.ko` 平台字符驱动（下降沿中断、25ms 工作队列消抖、环形队列、`.poll`、`ioctl`），切 Rockchip BSP `develop-4.19` 解决 `.gnu.linkonce.this_module` 段 `0x340` 对齐 `0x3c0` 的内核 Oops（异常报错）。主程序新增 `ctrl_thread` 用 `epoll` 满载联动，实测唤醒延迟 132 到 251 us，按键拍照落盘与输出实时状态，未加载驱动时自动降级。

### 智能门锁 · A/B 双分区 OTA
[仓库](https://github.com/TideGale/stm32-smart-lock-ota) · [发布页](https://github.com/TideGale/stm32-smart-lock-ota/releases/tag/v2.0-f407-final)

v2.0 已从 STM32F103 升级为自制 `STM32F407VET6` 集成底板并正式封版（512KB Flash / 128KB RAM / 168MHz；原 F103 v1.0 归档于 `v1.0-f103-final`）。自写 32KB Bootloader（引导加载程序）：扇区 2 独立存放元数据，magic 加 CRC32 双校验、整槽校验、trial 试启动、连续三次失败自动回滚。CRC32 用标准向量验证过（`123456789` → `0xCBF43926`），板载 W25Q128 划出 256KB OTA 暂存区。

软件跑 8 个 FreeRTOS 任务，接通 OLED 局部刷新、4×4 键盘队列与 3 次锁定、PE0 板载继电器锁控、AS608 触摸指纹与 ESP-01S 多 Broker 容灾 MQTT（消息队列遥测传输），并修掉调度前 `BASEPRI=5` 屏蔽 TIM6 时基导致的白屏坑。全功能 `AppB.bin`（35948 字节）A→B 零丢包升级转正，`BOOT_ADOPT_ENABLE=0` 严格校验封版，坏包三次失败自动 `rollback 1 → 0`。

## 作品集

https://tidegale.github.io/ （两个项目的实现细节、实测数据和已知限制都在这）

## 技术栈

C · STM32F407 / F103 · 自制 PCB 底板 · FreeRTOS · 嵌入式 Linux · 字符驱动 / `platform_driver` / `epoll` · V4L2 · ALSA · TCP/HTTP · MQTT · SPI / UART / I2C · Keil MDK · GCC 交叉编译

## 联系

19138380980@163.com
