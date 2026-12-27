# USDZ仿真器架构设计说明书

## 1. TL;DR

前端选择场景并控制共享会话；后端解析 USDZ/ZIP，把静态高斯、天空、道路和动态车辆准备到 GPU，在统一模拟时间下生成相机图像；车辆轨迹可来自 XOSC/esmini、资产回放或外部控车；图像与位姿通过 WebSocket/ROS 发出，并可可靠地异步写入 Log Server。资产服务独立管理动态高斯模型。

## 2. 系统全景

图中实线表示本项目的主要数据/控制连接；虚线表示可选链路。前端不直接连接数据库或 GPU worker，资产管理与运行日志也由独立服务负责。

![GPU Simulator Logging Pipeline-2026-12-15-024400.svg](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/X3lE8GKokGRkROJb/img/a86a7109-0a51-415d-99da-92e067cb78c2.svg)

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/X3lE8GKokGRkROJb/img/cbcac2f8-1cf7-4e85-beaf-7a662e45d98d.png)

## 3. 组件职责

| **组件** | **负责** |
| --- | --- |
| **Simulator 前端** | 选数据目录、资产和 XOSC；设模式、分辨率、帧率、预热、harm 与刚体半径；显示同步相机图和状态 |
| **FastAPI 会话服务** | 维护唯一共享仿真会话、WebSocket 客户端、命令校验、状态广播；管理 ROS 注册、队列及外部控车服务 |
| **GPU 渲染 worker** | 解码资产并独占 CUDA；更新自车/实例、渲染各相机、harm、JPEG 编码；将帧和遥测回传主服务 |
| **自车运动学进程** | 独立计算 2D 轨迹跟踪与自车状态；Simulation 的每次模拟步进由主进程请求并等待应答 |
| **资产服务** | 管理分类、模型 PLY、bbox、修正状态和模型下载；Spark 2 页面用于人工方向/尺寸校正和高斯 LOD 压缩 |
| **Log Server** | 存储运行元数据、实例绑定、帧时间轴、位姿和预测；JPEG 以分段文件保存，并提供查询/回放 UI |
| **场景交通** | esmini 从 XOSC/OpenDRIVE 计算实例车辆位姿；无 XOSC 时可接外部控制端；模型由资产服务提供 |
| **ROS 与导航** | 发布六路图像、自车位姿、导航和 trigger；收取 RosPrediction；Node.js worker 依据地图和路线生成导航文字 |

服务端口速查：Simulator API `8001`、Simulator 前端 `5183`、资产服务 `8003`、Log Server `8012`、外部车流 TCP `8002`。ROS topic 在 ROS master 中。

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/X3lE8GKokGRkROJb/img/60d99888-1fee-4d66-8399-f8be92a28a99.png?x-oss-process=image/crop,x_0,y_270,w_2720,h_1056/ignore-error,1)

## 4. 启动与加载：从选择资产到 GPU 就绪

`run_simulator.sh` 启动 API 和前端：后端监听 `8001`，前端监听 `5183`。前端连接 `/stream` 后先取得当前共享状态，再通过 `/scenes` 浏览数据目录。任何客户端启动场景都会影响所有已连接客户端；后来加入的客户端会收到最近帧和状态。

后端把选中的资产解析为本地路径，接受独立 `.usdz`、支持的 OmniRe 目录或仅含一个 USDZ 的 ZIP。CUDA 工作放在独立 `static_worker` 进程中：主 API 进程保持事件循环和网络响应，worker 一次解码模型、把 Gaussian 参数与天空纹理装入 GPU，然后逐帧更新位姿。这样，WebSocket 断开/停止时可以终止并回收整个渲染进程。

![GPU Simulator Logging Pipeline-2026-12-15-030453.svg](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/X3lE8GKokGRkROJb/img/ed96a52c-6b53-4b5a-9c1d-21f6799d4cab.svg)

所有帧共享一组 `frame_index`、模拟时间和 `stamp_us`；多视图只差 `camera_id` 与 JPEG 内容。这是同步显示、ROS 对时和 Log Server 关联的基础。

## 5. 渲染与仿真模式

### 静态与动态图层

静态背景、道路和天空在启动时解析。Gaussian splatting 负责几何与视角相关颜色；天空在几何之后按透明度补到背景。静态图层可运行时开关。地面 mesh 只参与碰撞查询，不会因为前端关闭道路高斯而失去物理支撑。

动态车有三种来源，按当前模式/场景配置选择：

| **来源** | **用途** | **位姿由谁提供** | **模型从哪里来** |
| --- | --- | --- | --- |
| **USDZ 内嵌实例轨迹** | Interactive 预览、Replay | 资产轨迹按各自时钟回放 | USDZ 内嵌 Gaussian |
| **XOSC + esmini** | Simulation 场景交通 | esmini 每步按 OpenDRIVE/XOSC 和 ego 状态更新其他实体 | 资产服务按 XOSC 目标名优先匹配，否则按类别随机匹配 |
| **外部车辆协议** | 接入独立控制端 | TCP 8002 注册车型并接收全局实例位姿快照 | 资产服务 PLY/Gaussian API |

XOSC 的 EGO 位置由本项目自车状态输入，不使用 esmini 对自车的回读作为权威状态。OpenDRIVE/map 与 NuRec scene-global 坐标在交通适配层转换。车辆尺寸来自所选模型的 bbox；高度与地面 mesh 做重力/接触处理。超出渲染半径的实例仍可进入日志快照，只是不参加当帧 rasterize。

### 三种运行路径

| **模式** | **时间推进** | **自车** | **实例车** | **对外行为** |
| --- | --- | --- | --- | --- |
| **Simulation · VLA 闭环** | 离散模拟步；等待推理时冻结 | LQR/运动学进程，预测 64 个 XY 点驱动 | XOSC/esmini 或外部协议 | 六路 ROS 图像/位姿/导航/trigger；日志 `tag=vla` |
| **Simulation · Replay** | 按设定 step 前进至资产轨迹末尾 | USDZ rig 轨迹完整 SE(3) 回放 | USDZ 内嵌刚体高斯和轨迹 | 不发 ROS；日志 `tag=replay` 并生成全零占位预测 |
| **Interactive** | 实时帧率 | 自由相机控制，不是自车动力学 | USDZ 实例轨迹循环播放 | 单路前视视图；WASD/QE/鼠标控制视角 |

Interactive 是自由观察器，不参与 VLA 自车动力学闭环。Simulation 可以被多端同时观察和控制，但会话只有一个；按钮操作由后端校验并广播给所有浏览器。

### VLA 步进闭环

预热和算法接管由配置/XOSC 流程决定。常见步进链路是：渲染一组多视图图像并暂停、发 trigger、等同一观察时刻的 RosPrediction、校验后将 64 个未来点交给自车模型，只推进一个仿真步，再以新的 ego 查询交通并生成下一组图像。网络推理等现实等待时间不会加进模拟时间。

![GPU Simulator Logging Pipeline-2026-12-15-030703.svg](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/X3lE8GKokGRkROJb/img/3a9648ed-531a-450e-868f-a66f24c49bb1.svg)

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/X3lE8GKokGRkROJb/img/7d15186b-3c5d-4432-8c0e-a6067e345cb1.png)

## 6. 资产服务：动态模型的独立来源

`assets_sql` 是独立 CPU 服务，**Spark 2 前端**用来检查模型方向、中心、尺寸并覆盖保存；数据库位于资产库目录，保存元数据和 PLY。修正坐标约定与模拟器一致：`+X` 前、`+Y` 左、`+Z` 上，原点为 bbox 中心。

场景开始时需要的模型会按资产 ID 从服务获取。渲染端可按 ETag/hash 复用缓存，模型安装到 worker 后逐帧渲染不请求网络。XOSC 的目标实例优先按 `clip id + ScenarioObject name` 找精确资产，未找到再按类别取模型。外部控车客户端可以通过资产列表获取可用 ID，并将模型 ID 与实例轨迹注册给模拟器。

![GPU Simulator Logging Pipeline-2026-12-15-031645.svg](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/X3lE8GKokGRkROJb/img/71831dc7-c771-4327-8bff-c00ee4dda107.svg)

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/X3lE8GKokGRkROJb/img/baf035fe-a1e8-4a81-8a1d-d19a4b61cf01.png)

## 7. ROS、导航与外部控制端

### ROS / Thor

启用 ROS 1 upstream 后，每个相机组共享 `stamp_us`，发布六路压缩图像、自车 xyz/quaternion 和导航文本。进入推理等待阶段后发送 `/alpamayo/trigger`；下游向 `/alpamayo/prediction` 返回 `RosPrediction`。主服务以 prediction 的 `t0_us` 查找本会话对应图像/自车状态，拒绝不匹配、重复、过期或格式不正确的结果，再交给运动学进程。

| **方向** | **ROS Topic** | **内容** |
| --- | --- | --- |
| **上游 → Thor** | `/camera/.../image_jpeg/compressed` × 6 | JPEG bytes，共享时间戳 |
| **上游 → Thor** | `/alpamayo_upstream/ego_pose` | 自车位置和 XYZW 朝向 |
| **上游 → Thor** | `/alpamayo_upstream/nav_text` | 当前导航英文文本 |
| **上游 → Thor** | `/alpamayo/trigger` | 当前观察 `stamp_us` 的推理触发 |
| **Thor → 上游** | `/alpamayo/prediction` | 原始 protobuf，64 组未来点及可选 CoT |

启动时使用所选 XOSC 的 OpenDRIVE 和资产 rig 路线初始化 Node.js worker，之后每帧只输入 ego map 位姿并返回文本。导航失败时有直行文本回退。

外部控车服务使用单独 TCP 连接：控制端注册车辆/资产 ID 并发送全局位姿；服务端定期向其发自车当前状态及有限长度历史，其职责与 ROS VLA 链路不同。

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/X3lE8GKokGRkROJb/img/fb6e3d54-803a-4263-8f82-23d249f579a6.png?x-oss-process=image/crop,x_66,y_221,w_2588,h_1309/ignore-error,1)

## 8. Log Server：高带宽图像与索引数据分开保存

Log Server 是运行记录服务，不在渲染关键路径同步等待 PostgreSQL。启用 `SIM_LOG_SERVER_URL` 后，仿真开始创建 log，随后把每帧相机 JPEG、时间、ego/entity 状态及相机内外参写入本地 SQLite WAL outbox；后台 uploader 异步按 log 顺序上传并重试。原始预测 protobuf 也按收到时刻存档。帧落盘写入本地 spool 失败会停止这次记录运行，避免报告成功却漏帧。

服务端 PostgreSQL 保存 run、实体、时间戳、帧/图像偏移和预测索引；JPEG 二进制写入 append-only 分段文件。查询时先按索引定位，再按 offset 取图像。Log Server UI 可按场景/tag 检索、同步回放六路图像和轨迹、查看预测，并执行预览/裁剪/删除。

![GPU Simulator Logging Pipeline-2026-12-15-060014.svg](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/X3lE8GKokGRkROJb/img/57b06c60-ddce-4e2b-b821-76dae695dc47.svg)

Replay 与 VLA 使用协议相同但 tag 隔离的接口：VLA `/api/*` 只访问 `tag=vla`，资产轨迹回放 `/api/replay/*` 只访问 `tag=replay`。Replay 没有模型真实输出；每帧记录 64 个全零点作为格式占位。

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/X3lE8GKokGRkROJb/img/8c00bbb2-aa95-4d20-91c1-494bfd5bd8ee.png?x-oss-process=image/crop,x_60,y_266,w_2594,h_1264/ignore-error,1)