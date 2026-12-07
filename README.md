# 数字孪生工业自动化控制平台

基于 **C#、WPF、.NET 10 与 OpenCvSharp** 的 Windows 工业自动化桌面项目。平台提供首页、模块导航和分类设置，当前接入 **识别与分拣系统**：从相机或本地图像建立产品档案，按轮廓面积与周长识别产品，并通过 TCP 向机器人或网关发送产品类型。

本仓库是使用 OpenCvSharp 的 WPF 版本。使用原生 C++ DLL 的独立版本见 [DigitalTwinIndustrialAutomationPlatform.NativeWpf](https://github.com/Nadoric/DigitalTwinIndustrialAutomationPlatform.NativeWpf)。

## 主要功能

| 功能 | 说明 |
| --- | --- |
| 模块化界面 | 首页卡片、侧边导航、识别工作区和分类参数弹窗；可在代码中注册新的 WPF 模块 |
| 图像文件 | 打开图片、导入文件夹、浏览文件、保存处理结果 |
| 相机采集 | 枚举 DirectShow 视频设备，选择并连接相机，手动预览、拍照和自动采样 |
| 图像处理 | 灰度、高斯／中值／双边／均值滤波、微分与边缘检测、阈值分割、形态学、直方图和模板匹配 |
| 轮廓测量 | 提取外轮廓，按最小面积筛选，测量像素面积与闭合周长 |
| 产品建档 | 保存产品名称、参考特征、原图、处理图、二值图和完整处理配方 |
| 自动识别 | 按产品配方循环采样，结合面积与周长误差判断；仅在唯一匹配时发送产品类型 |
| 机器人通信 | TCP 客户端发送 UTF-8 JSON 行报文，附带本机模拟服务端 |
| 运行记录 | 展示最近 300 条采样，完整记录写入 JSONL 文件，支持导出 |

## 开发环境

- Windows x64。
- .NET 10 SDK。
- 使用 Visual Studio 时，安装“.NET 桌面开发”工作负载，并使用支持 .NET 10 和 `.slnx` 的版本。
- 还原 NuGet 包时需要访问对应包源。

项目目标框架为 `net10.0-windows`，运行标识为 `win-x64`。主要依赖由 NuGet 管理：

| 依赖 | 项目配置版本 |
| --- | --- |
| OpenCvSharp4 | `4.13.0.20260627` |
| OpenCvSharp4.runtime.win | `4.13.0.20260627` |
| OpenCvSharp4.WpfExtensions | `4.13.0.20260627` |
| System.Management | `10.0.0` |

此版本不需要自行配置 OpenCV SDK 的头文件和链接库。若在目标电脑出现原生库加载失败，请检查 x64 依赖及 Microsoft Visual C++ x64 运行库。

## 获取与运行

```powershell
git clone https://github.com/Nadoric/DigitalTwinIndustrialAutomationPlatform.git
cd DigitalTwinIndustrialAutomationPlatform

dotnet restore .\DigitalTwinIndustrialAutomationPlatform.csproj
dotnet run --project .\DigitalTwinIndustrialAutomationPlatform.csproj
```

也可以用 Visual Studio 打开根目录的 `DigitalTwinIndustrialAutomationPlatform.slnx`，还原依赖后按 F5。

单独构建 Release：

```powershell
dotnet build .\DigitalTwinIndustrialAutomationPlatform.csproj -c Release
```

## 产品建档与识别流程

### 1. 建立产品档案

1. 从首页进入“识别与分拣系统”。
2. 通过“连接相机 → 拍照”获取图像，或选择“导入本地图像”。离线建档不要求连接相机或机器人。
3. 在滤波、边缘、轮廓等分类弹窗中设置处理参数，点击“滤波 + 轮廓测量”。
4. 恰好有一个满足最小面积的有效轮廓时，填写产品名称，选择保存目录并保存产品类。
5. 为其他产品重复操作，或使用“加载产品库”导入已有档案。

测量流程为：

```text
原图 → 灰度化 → 滤波 → 阈值分割或边缘检测
     → 可选边缘闭运算 → 外轮廓提取 → 面积与周长
```

每个产品类保存为独立目录：

```text
product_名称_GUID/
├─ product.json     产品信息、参考特征与处理配方
├─ original.png     原始图像
├─ processed.png    处理及测量标注图
└─ binary.png       参与轮廓提取的二值图
```

修改参数或切换图像后需要重新测量。“移出产品库”只移除索引，保留磁盘上的产品目录。

### 2. 连接机器人并自动识别

1. 加载产品类，确认图像分辨率、光照、相机视距和拍摄方向一致。
2. 填写机器人或网关的域名／IP、TCP 端口、面积误差、周长误差和采样频率。
3. 点击“连接机器人”，再点击“开始自动识别”。
4. 在运行记录中查看识别与发送结果；通过“停止识别”结束循环。

面积与周长分别按参考值计算相对误差。两项均在容差内，且只有一个产品类匹配时，才发送产品类型；无目标、多目标、无匹配、歧义或分辨率不一致时不发送。

采样频率支持 `0.1～20 Hz`。分析任务串行执行，处理过慢时跳过错过的采样时刻，实际频率受相机、算法和通信耗时影响。

### 3. 本机模拟机器人

在另一个终端运行：

```powershell
python .\tools\robot_tcp_simulator.py --host 127.0.0.1 --port 5000
```

在平台中填写 IP `127.0.0.1`、端口 `5000`。模拟服务端用于打印收到的报文，不控制实体设备；自动采样仍需可用相机。

平台作为 TCP 客户端，发送以换行分帧的 UTF-8 JSON（NDJSON）。机器人侧需要实现对应服务端或网关，并将 `productType` 或 `productId` 映射到自己的分拣程序。字段、示例和异常行为见 [机器人 TCP 通信协议](ROBOT_PROTOCOL.md)。

## 使用边界

- 当前实现的业务模块是图像识别与分拣。模块扩展采用代码注册方式，尚未提供动态 DLL 插件加载。
- 相机采集基于 DirectShow。仅被 Windows PnP 发现的工业相机不一定能取流，纯 GigE Vision、GenICam 或专有接口设备可能需要额外 SDK 适配。详见 [相机连接与兼容范围](CAMERA_SUPPORT.md)。
- 面积单位为 `px²`，周长单位为 `px`，尚未进行物理尺寸标定。外轮廓测量不扣除孔洞面积，也不累计内轮廓周长。
- 识别依据是面积与周长，特征相近的产品可能出现歧义，需要用实际样本验证容差。
- 同一实物持续出现在画面中时，每个匹配周期都会发送报文；当前没有到料触发、取走判断或去重。
- “已写入 TCP”不表示机器人已完成动作。当前没有动作 ACK，也不会在断线后自动重发或重连。

## 配置与日志

| 内容 | 默认位置 |
| --- | --- |
| 自动识别与机器人参数 | `%LOCALAPPDATA%\DigitalTwinIndustrialAutomationPlatform\recognition-automation.json` |
| 产品库路径索引 | `%LOCALAPPDATA%\DigitalTwinIndustrialAutomationPlatform\product-library.json` |
| 完整运行日志 | `%LOCALAPPDATA%\DigitalTwinIndustrialAutomationPlatform\run-logs\` |
| 图像处理与相机设置 | `%LOCALAPPDATA%\ProductIdentificationSorting\settings.json` |
| 产品档案及图片 | 建档时由用户选择的目录 |

载入产品样本会恢复其处理配方，并保留当前电脑的相机选择。运行记录页面支持导出完整日志。

## 打包 Windows 可执行程序

在项目根目录执行：

```powershell
.\Publish.ps1 -Version 1.0.1
```

也可使用根目录的 `Publish.cmd` 入口。脚本发布 Windows x64 自包含文件夹，检查程序及原生依赖后生成 ZIP 和 SHA-256 校验文件：

```text
artifacts/v1.0.1_时间_编号/
├─ publish/
├─ DigitalTwinIndustrialAutomationPlatform_v1.0.1_win-x64.zip
└─ DigitalTwinIndustrialAutomationPlatform_v1.0.1_win-x64.zip.sha256
```

目标电脑完整解压 ZIP 后运行 `DigitalTwinIndustrialAutomationPlatform.exe`，保留所有 DLL 和子目录。自包含包已包含 .NET 运行时；相机仍需兼容驱动，原生依赖可能需要 Visual C++ x64 运行库。

## 自动检查

仓库提供独立检查项目，可在安装 .NET 10 SDK 后运行：

```powershell
dotnet run --project .\tests\Verify.csproj -c Release
```

该项目直接引用识别、图像处理及部分服务代码。自动检查不能代替实际相机驱动、机器人通信与桌面交互的现场验证。

## 项目结构

```text
DigitalTwinIndustrialAutomationPlatform/
├─ MainWindow.xaml               平台布局与识别工作区
├─ MainWindow.*.cs               导航、模块、相机、命令与识别交互
├─ Platform/                     平台元数据与模块定义
├─ Cameras/                      设备枚举、标识解析与相机打开
├─ Services/                     图像算法、处理服务与退出协调
├─ Recognition/                  产品档案、配方、采样、识别与 TCP 通信
├─ Models/                       处理参数与应用模型
├─ Views/                        分类设置、相机连接等窗口
├─ Assets/                       应用图标与资源
├─ tests/                        独立检查项目
├─ tools/robot_tcp_simulator.py   本机 TCP 模拟服务端
├─ Publish.ps1                   自包含发布与 ZIP 打包
└─ Publish.cmd                   Windows 发布脚本入口
```

## 进一步阅读

- [识别流程、处理参数与运行说明](README_OpenCvSharp.md)
- [相机连接与兼容范围](CAMERA_SUPPORT.md)
- [机器人 TCP 通信协议](ROBOT_PROTOCOL.md)
- [新增平台模块指南](MODULE_EXTENSION_GUIDE.md)

## 开源许可证

本项目的原创程序代码采用 [GNU 通用公共许可证第 3 版](LICENSE)，仅适用第 3 版，SPDX 标识为 `GPL-3.0-only`。

第三方组件和资源继续适用各自的许可证。
