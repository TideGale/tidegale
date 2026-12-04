# 谭国强

嵌入式软件 · 2027 届 · 湖南科技学院 电子科学与技术

手上有两个嵌入式项目，一个跑在 Linux 用户态，一个基于裸机加 FreeRTOS（实时操作系统）。都按能跑、能测、能讲清楚来做，没做完的部分也直接写在仓库里，不藏。

## 项目

### RK3568 视频采集与推流终端
[仓库](https://github.com/TideGale/rk3568-video-stream) · [发布页](https://github.com/TideGale/rk3568-video-stream/releases/tag/v2.1-tts)

用 V4L2（Linux 视频采集框架）采集、环形缓冲加三线程解耦、HTTP MJPEG（动态 JPEG）推流和 framebuffer（帧缓冲）本地预览。实测 15.1fps，排查了七步才确认是摄像头固件锁死的，不是代码的问题。连续跑 32.8 分钟，推流 0 丢帧，393 个采样点内存没涨。

v2.0 到 v2.1 加了语音和播报。ALSA（Linux 音频架构）常开录音，门限 900 才落盘，然后送云端 ASR（语音识别），说「拍一张」就抓帧，问「桌上有什么」就让模型看图回答，最后 TTS（语音合成）念出来。四核 A55 跑不动本地大模型，所以端侧只留数据通路，重计算全放云端。

### 智能门锁 · A/B 双分区 OTA
[仓库](https://github.com/TideGale/stm32-smart-lock-ota) · [发布页](https://github.com/TideGale/stm32-smart-lock-ota/releases/tag/v1.0)

在 STM32F103 上自己写了 Bootloader（引导加载程序）：元数据 magic 加 CRC（循环冗余校验）双校验、选中槽校验、trial 试启动、连续三次失败自动回滚。CRC32 用标准向量验证过（`123456789` → `0xCBF43926`）。

v1.0 已经收尾。A→B→A 双镜像切换、坏包连续三次回滚、MQTT（消息队列遥测传输）远程开锁，三项都实测通过。

## 作品集

https://tidegale.github.io/ （两个项目的实现细节、实测数据和没做完的部分都在这）

## 技术栈

C · STM32（HAL / 寄存器） · FreeRTOS · 嵌入式 Linux · V4L2 · ALSA · TCP/HTTP · MQTT · SPI / UART / I2C · Keil MDK · GCC 交叉编译

## 联系

19138380980@163.com