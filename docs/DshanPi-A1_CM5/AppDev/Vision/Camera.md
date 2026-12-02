---
title: MIPI 摄像头图像采集
sidebar_position: 1
slug: /DshanPi-A1_CM5/AppDev/Camera
---

断电后接好 OV13850 模组，再给 DshanPI A1 CM5 上电。三个摄像头接口分别是 **CSI0、CSI1、CSI3**。在开发板上打开终端，完成首次登录后按以下步骤拍照。CLI 版和 GNOME 桌面版使用相同的命令。

配套的 Armbian 正式版镜像已内置拍照工具 `dshanpi-capture`。若终端提示 `command not found`，请核对所用镜像。[Armbian 镜像与发布说明](https://github.com/dshanpi/ArmBianOS/releases/tag/dshanpi-a1-cm5-2026.12.01-1)

![DshanPI A1 CM5 连接三个 OV13850 摄像头的全景，一根排线向左引出，另外两根向右引出](../../1-QuickStart/wiring/ov13850-three-cameras.webp)

:::tip 摄像头接线
上电前，可对照实拍图检查三个摄像头的接口位置、排线方向和卡扣状态。详见[《硬件连接》中的「接入三路 OV13850 摄像头」](../../1-QuickStart/HardwareConnections.md#ov13850-wiring)。
:::

## 1. 查看三个摄像头接口

OV13850 的图像经过 CSI 接收端和图像信号处理器（ISP），再由 Linux 提供采集节点。在板端终端列出三个接口：

```bash
dshanpi-capture --list
```

看输出的 `DEVICE` 列。下表是本次开机的结果，拍照时直接使用左侧接口名。需要在其他程序中指定设备时，请用中间的稳定路径，右侧的编号可能随启动而变化。

| 接口 | ISP 采集路径（BY-PATH） | 本次 DEVICE |
| --- | --- | --- |
| CSI0 | `/dev/v4l/by-path/platform-rkisp-vir0-video-index0` | `/dev/video33` |
| CSI1 | `/dev/v4l/by-path/platform-rkisp-vir1-video-index0` | `/dev/video42` |
| CSI3 | `/dev/v4l/by-path/platform-rkisp-vir3-video-index0` | `/dev/video51` |

## 2. 每个接口拍一张照片

以下命令各拍一张 **2112 × 1568** 的 JPEG，保存到当前用户的主目录。等终端打印照片路径后，再运行下一条。只接了一路时，运行对应接口的命令即可。

**CSI0**

```bash
dshanpi-capture CSI0 "$HOME/csi0.jpg"
```

**CSI1**

```bash
dshanpi-capture CSI1 "$HOME/csi1.jpg"
```

**CSI3**

```bash
dshanpi-capture CSI3 "$HOME/csi3.jpg"
```

在桌面的「文件 → 主目录」打开照片，对照三个镜头的朝向查看画面。在命令行中可用下列命令检查三张图片，输出应包含 `JPEG image data` 和 `2112x1568`。

```bash
file "$HOME/csi0.jpg" "$HOME/csi1.jpg" "$HOME/csi3.jpg"
```

## 3. 拍摄全分辨率或降噪照片

两种模式都输出 **4224 × 3136** 的 JPEG，保留完整视野和原始方向。先关闭相机预览或推流程序。拍摄时工具会临时切换共享 ISP，若提示 `sudo`，输入当前用户密码，等待拍摄完成再使用其他接口。

**全分辨率单张。** 以 CSI0 为例，运行：

```bash
dshanpi-capture --full CSI0 "$HOME/csi0-native.jpg"
```

**人像降噪。** `--portrait` 会对齐五帧以降低室内噪点。按下回车后，让相机和被摄对象保持稳定约半秒。

```bash
dshanpi-capture --portrait CSI0 "$HOME/csi0-portrait.jpg"
```

要拍其他接口，将命令里的 `CSI0` 和输出文件名一起替换即可。

## 使用 GStreamer 采集 JPEG（可选）

要在自己的 GStreamer 程序中使用摄像头，可通过稳定路径采集 ISP 输出的 NV12 图像。先在板端终端选择接口，例如：

```bash
port=CSI0
```

在同一终端运行下面的命令。它采集 80 帧，让自动曝光和白平衡有时间稳定；临时 JPEG 在内存中反复覆盖，最后一帧保存到主目录。测试另外两路时，将上面的 `port` 改为 `CSI1` 或 `CSI3`。

```bash
(
  set -eu
  tmp=$(mktemp /dev/shm/ov13850-XXXXXX)
  trap 'rm -f -- "$tmp"' EXIT
  gst-launch-1.0 -q v4l2src device="/dev/v4l/by-path/platform-rkisp-vir${port#CSI}-video-index0" io-mode=mmap num-buffers=80 \
    ! 'video/x-raw,format=NV12,width=2112,height=1568' \
    ! jpegenc quality=95 ! multifilesink location="$tmp"
  test -s "$tmp"
  mv -fT -- "$tmp" "$HOME/ov13850-$port.jpg"
  file "$HOME/ov13850-$port.jpg"
)
```

## 三路摄像头实测结果 {#cm5-实测步骤与结果}

实测使用一块接有三只 OV13850 的 DshanPI A1 CM5，在已安装 `dshanpi-capture` 的 Armbian 系统上逐路拍照。板端内核为 `6.1.115-vendor-rk3576-dshanpi-a1-cm5`。下表记录这套系统的采集结果，该版本的烧录与启动验证状态见上方发布说明。

以下三张原图按第 2 节的默认模式逐路拍摄，分辨率均为 **2112 × 1568**。点击照片可查看原图。

<div style={{display: 'flex', flexWrap: 'wrap', gap: '1rem', marginBottom: '1rem'}}>
  <figure style={{flex: '1 1 190px', margin: 0}}>
    <a href={require('./ov13850/csi0.jpg').default}>
      <img src={require('./ov13850/csi0.jpg').default} alt="CSI0 实拍：窗边墙面和顶部灯具" width="2112" height="1568" style={{width: '100%', height: 'auto'}} />
    </a>
    <figcaption>CSI0</figcaption>
  </figure>
  <figure style={{flex: '1 1 190px', margin: 0}}>
    <a href={require('./ov13850/csi1.jpg').default}>
      <img src={require('./ov13850/csi1.jpg').default} alt="CSI1 实拍：倾斜的窗框和窗外横梁" width="2112" height="1568" style={{width: '100%', height: 'auto'}} />
    </a>
    <figcaption>CSI1</figcaption>
  </figure>
  <figure style={{flex: '1 1 190px', margin: 0}}>
    <a href={require('./ov13850/csi3.jpg').default}>
      <img src={require('./ov13850/csi3.jpg').default} alt="CSI3 实拍：窗框上方的墙面和线缆" width="2112" height="1568" style={{width: '100%', height: 'auto'}} />
    </a>
    <figcaption>CSI3</figcaption>
  </figure>
</div>

下表记录此前四种采集方式生成的 JPEG 大小（字节）。照片大小随画面变化，复测时以能打开图片、分辨率正确为准。

| 接口 | 默认拍照（2112 × 1568） | 全分辨率（4224 × 3136） | 人像降噪（4224 × 3136） | GStreamer（2112 × 1568） |
| --- | ---: | ---: | ---: | ---: |
| CSI0 | 639,478 | 3,058,721 | 2,364,962 | 648,009 |
| CSI1 | 537,562 | 2,814,596 | 2,230,950 | 567,500 |
| CSI3 | 523,181 | 2,304,455 | 1,822,580 | 545,453 |

12 张照片均已完整解码。全分辨率和人像拍摄结束后，再按上面的 GStreamer 步骤采集，三路都恢复了 2112 × 1568 输出，`rkaiq_3A.service` 状态为 `active`。

## 未识别接口或采集失败

- **接口显示 `unavailable`**：断电后检查对应接口的排线方向和卡扣，再开机运行 `dshanpi-capture --list`。
- **节点存在但没有照片**：先关闭其他相机程序，确认输出目录可写，再检查自动曝光和白平衡服务。正常运行时可看到 `Active: active (running)`。

```bash
systemctl status rkaiq_3A.service --no-pager
```

需要进一步核对格式时，用 `v4l2-ctl` 查询该接口。以下以 CSI0 为例：

```bash
v4l2-ctl -d /dev/v4l/by-path/platform-rkisp-vir0-video-index0 --get-fmt-video
```

若需要检查传感器连接，运行 `v4l2-ctl --list-devices` 查看 V4L2 设备，用 `media-ctl -p -d /dev/mediaN` 查看对应媒体设备的拓扑，把 `N` 换成实际编号。查找传感器名称 `ov13850` 和 ISP 主通道 `rkisp_mainpath`。Ubuntu 中这两项工具由 `v4l-utils` 提供。

## 把摄像头画面交给 NPU

先采集三帧作为输入，后续检测结果就能与同一批原图对照。以下以 CSI1 为例。先关闭其他占用相机的程序。

```bash
mkdir -p ~/cm5-frames
gst-launch-1.0 -q v4l2src device=/dev/v4l/by-path/platform-rkisp-vir1-video-index0 num-buffers=3 ! video/x-raw,format=NV12 ! videoconvert ! videoscale ! video/x-raw,width=640,height=480 ! jpegenc ! multifilesink location="$HOME/cm5-frames/frame-%02d.jpg"
```

例如，完成 [YOLOv8 部署](../RKNN/YOLOv8.md) 后，在板上逐帧推理，并给每帧结果单独命名。

**在板上进入 YOLOv8 目录。** 让程序能找到示例自带的运行库。

```bash
cd ~/rknn_yolov8_demo
export LD_LIBRARY_PATH="$PWD/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
```

**逐张检测。** 整段复制循环，每张输入图都会得到独立的结果图。

```bash
for frame in "$HOME"/cm5-frames/frame-*.jpg; do
    ./rknn_yolov8_demo model/yolov8.rknn "$frame" || break
    cp out.png "${frame%.jpg}-result.png"
done
```

此前的 RKNN 示例验证中，RetinaFace、YOLOv8 检测、姿态、分割和 PP-OCR 程序均对三帧相机图像完成了推理。画面中的物体会随镜头朝向变化。

## 从 OV13850 采集并转换 100 帧

这一扩展示例使用 `v4l2-ctl`、`ffmpeg` 和 `ffprobe`。以 CSI1 为例，在空目录中操作，约需 300 MiB 空间保存原始帧。先指定采集节点。

```bash
node=/dev/v4l/by-path/platform-rkisp-vir1-video-index0
```

**采集原始画面。** 第一条保存单帧，第二条保存 100 帧，两条命令均包含续行。

```bash
v4l2-ctl -d "$node" --set-fmt-video=width=1920,height=1080,pixelformat=NV12 \
  --stream-mmap --stream-count=1 --stream-to=one.nv12
v4l2-ctl -d "$node" --set-fmt-video=width=1920,height=1080,pixelformat=NV12 \
  --stream-mmap --stream-count=100 --stream-to=clip.nv12
```

**核对采集长度。** 比较两个文件的字节数。

```bash
wc -c one.nv12
wc -c clip.nv12
```

**转换为便于查看的格式。** 分别生成 PNG 图片和 MP4 视频。

```bash
ffmpeg -v error -f rawvideo -pix_fmt nv12 -s 1920x1080 -r 30 -i one.nv12 -frames:v 1 -pix_fmt rgb24 frame.png
ffmpeg -v error -f rawvideo -pix_fmt nv12 -s 1920x1080 -r 30 -i clip.nv12 -c:v libx264 -preset fast -crf 23 -pix_fmt yuv420p clip.mp4
```

单帧 NV12 文件没有文件头，转换时须指定采集宽高与像素格式。示例按 30 帧/秒编码视频。

**查看视频信息。** 在输出中核对编码、宽高和帧数。

```bash
ffprobe -v error -show_entries stream=codec_name,width,height,nb_frames -of default=nw=1 clip.mp4
```

此前 1080p 采集示例的输出如下。

```text
3110400 one.nv12
311040000 clip.nv12
codec_name=h264
width=1920
height=1080
nb_frames=100
```
