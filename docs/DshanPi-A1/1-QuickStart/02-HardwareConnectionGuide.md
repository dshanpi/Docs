---
sidebar_position: 2
---

# 硬件连接指南

:::tip 提示
本指南针对首次使用 **DshanPi-A1** 开发板的用户，详细阐述标准的接线与开机流程，确保系统能够安全、正常运行。

开发板出厂默认烧录 **Armbian** 系统，请务必按照以下步骤完成硬件连接，再进行首次启动设置。
:::

## 快速启动连接图

```mermaid
flowchart TD
    Power["电源适配器"] -->|"Type-C 30W"| Board["DshanPi-A1 开发板"]
    Board -->|"HDMI"| Monitor["显示器"]
    Mouse["USB 鼠标"] -->|"USB"| Board
    Keyboard["USB 键盘"] -->|"USB"| Board
    Ethernet["网线"] -.->|"RJ45 (可选)"| Board
    TFCard["TF/SD 卡"] -.->|"Slot (可选)"| Board
```

## 基础硬件连接

### 1. 连接鼠标与键盘

*   **准备工作**：一套标准 USB 接口的鼠标和键盘（有线或无线均可）。
*   **操作步骤**：
    1.  将 USB 键盘和鼠标分别插入开发板的 USB 接口（支持 USB 2.0/3.0）。
    2.  如果是无线键鼠套装，将无线接收器插入任一 USB 接口即可。
*   **注意事项**：
    *   暂不支持蓝牙键盘/鼠标在 BIOS/Bootloader 阶段使用。
    *   请确保接口插紧，避免接触不良。

<div style={{display: 'flex', justifyContent: 'center', gap: '20px', flexWrap: 'wrap'}}>
  <img src={require('./images/connect-rk3576.png').default} alt="连接示意图" style={{maxWidth: '45%', borderRadius: '8px'}} />
  <img src={require('./images/mousekey.png').default} alt="键鼠连接" style={{maxWidth: '45%', borderRadius: '8px'}} />
</div>

### 2. 连接显示器 (HDMI)

*   **准备工作**：
    *   1 根标准 HDMI 线。
    *   1 台支持 HDMI 输入的显示器或电视。
*   **操作步骤**：
    1.  将 HDMI 线的一端插入开发板的 **HDMI OUT** 接口。
    2.  另一端连接至显示设备的 HDMI 输入口。
    3.  开启显示器并切换至对应的 HDMI 信号源。
*   **说明**：建议使用高质量 HDMI 线材以确保 4K/8K 画面传输稳定。

<img src={require('./images/DSC04484.JPG').default} alt="HDMI 连接" style={{display: 'block', margin: '20px auto', maxWidth: '80%', borderRadius: '8px'}} />

### 3. 连接电源 (PD 30W)

*   **推荐设备**：官方认证的 **30W PD 电源适配器**。
*   **操作步骤**：
    1.  确认所有外设（显示器、键鼠等）已连接完毕。
    2.  将 Type-C 电源线插入开发板的 **Type-C 供电接口**。
    3.  接通电源，开发板将自动启动。
*   **⚠️ 警告**：
    *   **严禁使用非 PD 协议或功率低于 30W 的电源适配器**，这可能导致系统不稳定或重启。
    *   使用非官方电源适配器造成的硬件损坏不在保修范围内。

<img src={require('./images/DSC04493.JPG').default} alt="电源连接" style={{display: 'block', margin: '20px auto', maxWidth: '80%', borderRadius: '8px'}} />

---

## 进阶硬件连接

### 串口调试 (Serial Debug)

通过 USB 转 TTL 模块连接开发板的调试串口，可用于底层调试和系统日志查看。

**接线定义：**

| DshanPi-A1 引脚 | USB 转 TTL 模块引脚 |
| :---: | :---: |
| **TX** | RX |
| **RX** | TX |
| **GND** | GND |
| VCC | (无需连接) |

**引脚位置示意：**

为了清晰展示引脚定义，请参考下图：

<img src={require('./images/image-20250815181740800.png').default} alt="引脚定义" style={{display: 'block', margin: '20px auto', maxWidth: '80%', borderRadius: '8px', border: '1px solid #eee'}} />

**实物连接效果：**

<img src={require('./images/DSC04501.JPG').default} alt="实物连接" style={{display: 'block', margin: '20px auto', maxWidth: '80%', borderRadius: '8px'}} />

### PCIe WiFi 模块安装

开发板正面右上方预留了 M.2 Key-E 接口，支持安装 PCIe WiFi 6 模块。

1.  **对准接口**：将模块金手指对准 M.2 插槽缺口插入。
2.  **固定模块**：按下模块尾部，拧紧固定螺丝。

<div style={{display: 'flex', justifyContent: 'center', gap: '20px', flexWrap: 'wrap'}}>
  <img src={require('./images/image-20250815183138116.png').default} alt="M.2 接口" style={{maxWidth: '45%', borderRadius: '8px'}} />
  <img src={require('./images/DSC04479.JPG').default} alt="安装完成" style={{maxWidth: '45%', borderRadius: '8px'}} />
</div>

### MIPI 摄像头模块安装 {#mipi-camera-installation}

以下以 **DshanPi-A1** 和 **OV13850 摄像头模块**为例。使用配套的橙色定制 FPC 排线，排线上印有 `DshanPI-Camera41To22-FPC V1`。

:::warning 断电后按 1 脚方向接线
插拔排线前，先关闭开发板并拔下 Type-C 电源。定制 FPC 有固定的连接方向，**摄像头模块的 1 脚必须与排线的 1 脚对齐**。请按下图核对两端的朝向，再接通电源。
:::

**1. 连接摄像头模块端。** 将模块背面朝上，让 `CAM-OV13850-V1.0` 字样正对自己、排线座位于字样下方。按图 2 核对两个红箭头：上箭头指向模块的 1 脚，下箭头指向 FPC 的 1 脚，两者都在图中右侧。打开模块端卡扣，保持两处 1 脚对齐，将排线平直插到底，再合上卡扣。

<div className="row">
  <figure className="col col--6" style={{margin: '0 0 1rem'}}>
    <img src={require('./images/a1-ov13850-module-cable.webp').default} alt="OV13850 模块背面已接上橙色定制 FPC，另一端留给开发板" loading="lazy" />
    <figcaption>图 1　摄像头模块与配套的定制排线</figcaption>
  </figure>
  <figure className="col col--6" style={{margin: '0 0 1rem'}}>
    <img src={require('./images/a1-ov13850-module-pin1.webp').default} alt="两个红箭头上下对齐，上方标出模块排线座右端的 1 脚，下方标出排线右侧的 1 脚" loading="lazy" />
    <figcaption>图 2　模块 1 脚与 FPC 1 脚在插座同一侧</figcaption>
  </figure>
</div>

**2. 连接开发板端。** 将开发板翻到背面，找到 **TF 卡座旁**标有 `MIPI CSI3/4` 的插座。打开卡扣，将排线另一端印有白色型号字样的一面朝向自己，使排线 1 脚位于**靠近 TF 卡座的一侧**（图 3 红箭头处）。对齐座口，平直插入，再扣好卡扣。

<figure style={{maxWidth: '34rem', margin: '0 0 1rem'}}>
  <img src={require('./images/a1-ov13850-board-pin1.webp').default} alt="开发板背面，定制 FPC 插入 MIPI CSI3/4 插座，红箭头指向靠 TF 卡座一侧的 1 脚" loading="lazy" />
  <figcaption>图 3　板端插接方向，排线上的白色型号字样可见</figcaption>
</figure>

**3. 上电前核对接线。** 对照图 4 检查排线两端分别接在模块和 `MIPI CSI3/4` 插座中。确认排线两端都已插正、卡扣已扣平，再接回电源。图 5 展示镜头朝上时的走线。

<div className="row">
  <figure className="col col--6" style={{margin: '0 0 1rem'}}>
    <img src={require('./images/a1-ov13850-board-overview.webp').default} alt="A1 开发板背面全景，排线从 TF 卡座旁的 CSI 接口引出，连到 OV13850 模块背面" loading="lazy" />
    <figcaption>图 4　开发板背面与摄像头模块的完整接线</figcaption>
  </figure>
  <figure className="col col--6" style={{margin: '0 0 1rem'}}>
    <img src={require('./images/a1-ov13850-lens-overview.webp').default} alt="镜头朝上，橙色排线从开发板边缘伸出并连接摄像头模块" loading="lazy" />
    <figcaption>图 5　镜头朝上时的安装效果</figcaption>
  </figure>
</div>

### 散热器安装

为保证高性能运行时的稳定性，建议安装主动散热器。

1.  **对准孔位**：将散热器底座对准开发板上的两个安装孔。
2.  **按压固定**：分别按下两个固定柱的卡扣，直至听到“咔哒”声。
3.  **连接风扇**：将风扇电源线插入板载风扇接口（注意正负极防呆设计）。

<div style={{display: 'flex', justifyContent: 'center', gap: '20px', flexWrap: 'wrap'}}>
  <img src={require('./images/image-20250815182521338.png').default} alt="对准孔位" style={{maxWidth: '45%', borderRadius: '8px'}} />
  <img src={require('./images/DSC04465.JPG').default} alt="安装完成" style={{maxWidth: '45%', borderRadius: '8px'}} />
</div>

### HDMI-IN 视频输入

DshanPi-A1 支持 **HDMI-IN** 功能，可作为视频采集卡使用。

*   使用 Micro HDMI 转标准 HDMI 线缆，将 PC 或其他视频源连接至开发板的 **HDMI IN** 接口。

<img src={require('./images/DSC04498.JPG').default} alt="HDMI-IN 连接" style={{display: 'block', margin: '20px auto', maxWidth: '80%', borderRadius: '8px'}} />

### DP 显示输出 (Type-C)

开发板的 USB 3.0 OTG 接口支持 **DP Alt Mode**，可连接 Type-C 显示器或通过转接线连接 DP 显示器。

*   将 Type-C 线缆一端插入开发板的 **USB 3.0 OTG** 接口，另一端连接显示设备。

<img src={require('./images/DSC04497.JPG').default} alt="DP 连接" style={{display: 'block', margin: '20px auto', maxWidth: '80%', borderRadius: '8px'}} />
