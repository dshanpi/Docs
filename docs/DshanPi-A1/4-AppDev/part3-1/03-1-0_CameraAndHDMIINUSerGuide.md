---
sidebar_position: 1
---
# HDMI IN与摄像头

## 0.前言

在发行版系统中安装v4l-utils库，执行如下命令安装：

```
sudo apt install v4l-utils
```



由于获取的图像是原始文件，为了方便查看可以使用FFMPEG库将原始文件封装成PNG或MP4文件

```
sudo apt install ffmpeg
```



## 1.HDMI IN

- **HDMI OUT**（输出）：把画面/声音 **发送给** 电视、显示器。
- **HDMI IN**（输入）：把外部设备（如电脑、游戏机、相机）的画面/声音 **接入到本设备**。

| 设备类型                         | HDMI IN 用途                                        |
| -------------------------------- | --------------------------------------------------- |
| **采集卡（Video Capture Card）** | 把相机/电脑的 HDMI 信号输入到电脑，用于直播、录制。 |
| **电视/显示器**                  | 接收来自电脑、机顶盒、PS5 的 HDMI 信号并显示。      |
| **KVM 切换器**                   | 多台电脑共用一台显示器，通过 HDMI IN 切换输入源。   |
| **嵌入式板卡（如 RK3576）**      | 把 HDMI 信号输入到板卡，进行图像处理或 AI 分析。    |

问：那么我该怎么使用HDMI IN? 

答：与摄像头使用方式一样。也就是直接访问`/dev/video0`节点即可获取数据。



将电脑输出的画面使用HDMI OUT设备 数据线 接入开发板的HDMI IN接口。

![image-20250829111514696](${images}/image-20250829111514696.png)

### 1.1  拍摄图像

使用v4l-utils库，访问摄像头节点即可获取一张图像：

```
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap --stream-to=camera.nv12 --stream-count=1
```

使用ffmpeg封装成PNG图片

```
ffmpeg -f rawvideo -pix_fmt nv12 -s 1920x1080 -i camera.nv12 -frames:v 1 -pix_fmt rgb24 camera.png
```

使用ffplay查看PNG图片

```
ffplay camera.png
```



### 1.2 拍摄视频

使用v4l-utils库，访问摄像头节点即可获取100帧图像：

```
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap --stream-to=camera.nv12 --stream-count=100
```

使用ffmpeg封装成MP4视频

```
ffmpeg -f rawvideo -pix_fmt nv12 -s 1920x1080 -r 30 -i camera.nv12 -c:v libx264 -preset fast -crf 23 -pix_fmt yuv420p camera.mp4
```

使用ffplay查看MP4视频

```
ffplay camera.mp4
```



## 2.Camera

### 2.1 USB Camera

​	USB Camera（USB 摄像头）是一类通过 **USB 接口** 与主机（PC、嵌入式板卡、手机、平板等）相连的 **即插即用视频采集设备**。它内部集成了 **镜头、图像传感器（CMOS/CCD）、ISP 处理单元、USB 控制器和 UVC 协议固件**，把光学信号直接转成 USB 视频数据流，供操作系统或 App 调用。



使用v4l-utils库，访问摄像头节点(以video11为例)即可获取一张图像：

> 注意：这里可通过拔插USB摄像头，查看`ls /dev/video*`了解USB摄像头的节点号

```
v4l2-ctl -d /dev/video11 --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap --stream-to=camera.nv12 --stream-count=1
```

使用ffmpeg封装成PNG图片

```
ffmpeg -f rawvideo -pix_fmt nv12 -s 1920x1080 -i camera.nv12 -frames:v 1 -pix_fmt rgb24 camera.png
```

使用ffplay查看PNG图片

```
ffplay camera.png
```



使用v4l-utils库，访问摄像头节点即可获取100帧图像：	

```
v4l2-ctl -d /dev/video11 --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap --stream-to=camera.nv12 --stream-count=100
```

使用ffmpeg封装成MP4视频

```
ffmpeg -f rawvideo -pix_fmt nv12 -s 1920x1080 -r 30 -i camera.nv12 -c:v libx264 -preset fast -crf 23 -pix_fmt yuv420p camera.mp4
```

使用ffplay查看MP4视频

```
ffplay camera.mp4
```



### 2.2 MIPI Camera {#22-mipi-camera}

:::info 测试前准备

请使用 DshanPi-A1 最新的 Armbian GNOME 桌面镜像（[GitHub 发布页](https://github.com/dshanpi/ArmBianOS/releases/tag/dshanpi-a1-2026.12.01-1) 或[百度网盘，提取码 `m423`](https://pan.baidu.com/s/1U3YbTjk5BUr7qVCCRld7yA?pwd=m423)）。开发板断电后，按[实物接线图](../../1-QuickStart/02-HardwareConnectionGuide.md#mipi-camera-installation)将 OV13850 接到 TF 卡座旁的 **MIPI CSI3/4** 接口。

:::

![OV13850 接线示意图：蓝色引线分别标出摄像头模块和 TF 卡座旁的 MIPI CSI3/4 接口](${images}/a1-ov13850-csi3-wiring-guide.webp)

#### 使用测试命令拍摄图像

在普通用户终端运行 `a1cam` 拍摄全分辨率 JPEG 照片，文件按拍摄时间命名并保存到主目录。

```bash
photo="$HOME/ov13850-$(date +%Y%m%d-%H%M%S).jpg"
a1cam "$photo"
file "$photo"
```

`file` 应显示 `JPEG` 和 `4224x3136`。拍摄后，`a1cam` 自动恢复到 2112 × 1568 预览模式。省略文件名时，照片保存在当前目录。

#### 用 GStreamer 保存预览分辨率照片

:::info

如果尚未安装 GStreamer，请先按[安装 GStreamer 及 RTSP 插件](../part3-2/03-2-2_GStreamerVideoStreaming.md#21-安装-gstreamer-及-rtsp-插件)一节完成安装，再返回本节继续测试摄像头。

:::

以普通用户运行以下命令，连续采集 80 帧，让自动曝光和白平衡趋于稳定。最后一帧保存为 `~/ov13850-warm.jpg`，再次运行会覆盖该文件。

```bash
tmp=$(mktemp /dev/shm/ov13850-XXXXXX)
gst-launch-1.0 -q \
  v4l2src device=/dev/v4l/by-path/platform-rkisp-vir3-video-index0 io-mode=mmap num-buffers=80 \
  ! 'video/x-raw,format=NV12,width=2112,height=1568' \
  ! jpegenc quality=95 \
  ! multifilesink location="$tmp" \
  && mv "$tmp" "$HOME/ov13850-warm.jpg"
```

检查照片尺寸和 RKAIQ 服务状态，预期分别为 `2112x1568` 和 `active`。

```bash
file "$HOME/ov13850-warm.jpg"
systemctl is-active rkaiq_3A.service
```

#### 查询 OV13850 设备节点

下表列出 A1 测试板上的设备编号。编号可能随启动而变化，采集脚本请使用 `/dev/v4l/by-path/` 下的路径。

| 功能 | 测试板上的设备 | 用途 |
| --- | --- | --- |
| ISP 主输出（`rkisp_mainpath`） | `/dev/v4l/by-path/platform-rkisp-vir3-video-index0` → `/dev/video22` | 获取经过 ISP 处理的图像，供本节两个拍照示例使用 |
| ISP 辅输出（`rkisp_selfpath`） | `/dev/v4l/by-path/platform-rkisp-vir3-video-index1` → `/dev/video23` | 获取第二路 ISP 处理后的图像流 |
| CSI 原始输出（`stream_cif_mipi_id0`） | `/dev/v4l/by-path/platform-rkcif-mipi-lvds3-video-index0` → `/dev/video11` | 读取 ISP 处理前的 10 位 Bayer 数据（`BG10`） |
| OV13850 传感器（`m01_f_ov13850 3-0010`） | `/dev/v4l-subdev5` | 查询传感器格式和控制项 |
| CSI 与 ISP 媒体拓扑 | `/dev/media1`（`rkcif-mipi-lvds3`）、`/dev/media2`（`rkisp0`） | 用 `media-ctl` 查看采集链路，测试板上的 ISP 子设备为 `/dev/v4l-subdev6` |
| RKAIQ 统计与 ISP 参数 | `/dev/video28`（`rkisp-statistics`）、`/dev/video29`（`rkisp-input-params`） | 在 ISP 与 RKAIQ 之间传递统计数据和参数 |

运行以下命令可查看当前开发板的 ISP 主输出节点、V4L2 设备和媒体拓扑。

```bash
readlink -f /dev/v4l/by-path/platform-rkisp-vir3-video-index0
v4l2-ctl --list-devices
for dev in /dev/media*; do
  [ -c "$dev" ] && media-ctl -d "$dev" -p
done
```

