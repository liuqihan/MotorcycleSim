# readme for vla通信调试

# 此文档仅用于调试vla板端通信

## 启动命令

首先启动服务器

```bash
cd /home/liuqihan/gjm/01_projects/transRigRender
bash ./run_simulator.sh
```

启动成功后, 在浏览器访问以下链接

http://localhost:5183/simulator

在页面上设定帧率后, 点击 Start simulation 按钮,等待进度条走完看到图像则代表成功运行.

## 图像发送

这个 WebSocket 接口的路径是 /stream。一帧图像从生成到显示的流程是：

1.  [backend_sim/static_scene.py (line 257)](/home/liuqihan/gjm/01_projects/transRigRender/backend_sim/static_scene.py:257)：PyTurboJPEG 将 RGB 图像编码为 JPEG，再转为 Base64，放入 type: "frame" 消息的 image 字段。
    
2.  [backend\_sim/broadcast.py (line 125)](/home/liuqihan/gjm/01_projects/transRigRender/backend_sim/broadcast.py:125)：消息被序列化为 JSON，并分发到客户端队列。
    
3.  [backend\_sim/api.py (line 134)](/home/liuqihan/gjm/01_projects/transRigRender/backend_sim/api.py:134)：从队列取出消息，通过 WebSocket 文本消息发送。
    
4.  [frontend/src/hooks/useSimulator.ts (line 131)](/home/liuqihan/gjm/01_projects/transRigRender/frontend/src/hooks/useSimulator.ts:131)：前端接收消息；[SimulatorMonitor.tsx (line 114)](/home/liuqihan/gjm/01_projects/transRigRender/frontend/src/components/SimulatorMonitor.tsx:114) 将 frame.image 放入 <img> 显示。
    

## vla模拟发送和消息接回

条链路分成两种通信方式：客户端通过 HTTP 获取场景轨迹和车辆状态，通过 ROS 2 发布模拟 VLA 计划；后端收到 ROS 消息后，再通过进程管道交给车辆控制进程。

```mermaid
flowchart LR
    A["USDZ rig_trajectories.json"] --> B["后端读取场景轨迹"]
    B --> C["HTTP /ego/trajectory"]
    D["车辆进程实时状态"] --> E["HTTP /ego/state"]
    C --> F["模拟 VLA 客户端"]
    E --> F
    F --> G["生成 64 点计划<br/>模拟 300 ms 延迟"]
    G --> H["ROS 2 /transrig/vla/plan<br/>String + JSON"]
    H --> I["后端 ROS 订阅、JSON 解码和校验"]
    I --> J["stdin 管道"]
    J --> K["车辆进程 / LQR 模型"]
```

1.  客户端获取轨迹和当前状态。 [tools/simulate_vla_client.py (line 145)](/home/liuqihan/gjm/01_projects/transRigRender/tools/simulate_vla_client.py:145) 默认每 0.1 秒请求一次 GET /ego/state；首次连接或场景会话变化时，请求 GET /ego/trajectory。对应的后端接口在 [backend\_sim/api.py (line 80)](/home/liuqihan/gjm/01_projects/transRigRender/backend_sim/api.py:80)，轨迹响应由 [backend\_sim/broadcast.py (line 101)](/home/liuqihan/gjm/01_projects/transRigRender/backend_sim/broadcast.py:101) 组装，包含相对轨迹点、初始位姿和参考速度。
    
2.  客户端生成模拟计划。 [tools/simulate_vla_client.py (line 36)](/home/liuqihan/gjm/01_projects/transRigRender/tools/simulate_vla_client.py:36) 的 RouteSampler 根据初始位姿将相对轨迹点转换回场景平面坐标，再将当前车的位置投影到轨迹上。[make\_plan (line 85)](/home/liuqihan/gjm/01_projects/transRigRender/tools/simulate_vla_client.py:85) 沿轨迹按参考速度采样，并转换成当前观测时刻的自车坐标系，生成 64 个点，间隔 0.1 秒，覆盖未来 6.4 秒。默认参考速度为 5 m/s；采样到轨迹末尾后会停留在末点。
    
3.  模拟推理延迟并发布。 [tools/simulate_vla_client.py (line 169)](/home/liuqihan/gjm/01_projects/transRigRender/tools/simulate_vla_client.py:169) 将计划放进待发送队列，默认延迟 0.3 秒。到期后把计划序列化为 JSON，放进 std\_msgs/msg/String.data，发布到 ROS 2 topic /transrig/vla/plan。发布日志中的 subscribers 是发现的订阅者数量，不代表计划已经被后端接受或应用。
    
4.  后端接收并解码。 后端启动时创建 ROS 订阅者；[backend_sim/ros_vla.py (line 21)](/home/liuqihan/gjm/01_projects/transRigRender/backend_sim/ros_vla.py:21) 订阅同一个 topic，回调把 message.data 交给后端 asyncio 事件循环。[backend\_sim/api.py (line 103)](/home/liuqihan/gjm/01_projects/transRigRender/backend_sim/api.py:103) 使用 json.loads 解码，再校验字段、64 个二维点、时间间隔以及当前 session\_id。校验失败会记录 Rejected ROS VLA plan 警告。
    
5.  转发给真实运行的车辆进程。 校验通过后，[backend\_sim/broadcast.py (line 113)](/home/liuqihan/gjm/01_projects/transRigRender/backend_sim/broadcast.py:113) 调用 ego.submit；[backend_sim/ego_runtime.py (line 32)](/home/liuqihan/gjm/01_projects/transRigRender/backend_sim/ego_runtime.py:32) 将计划编码成一行 JSON，写入车辆子进程的标准输入。[backend_sim/ego_worker.py (line 19)](/home/liuqihan/gjm/01_projects/transRigRender/backend_sim/ego_worker.py:19) 读取并再次解码，检查计划是否过期、观测时间是否有效，然后调用 model.update_vla_plan(...)。车辆模型以独立的 100 Hz 时钟运行。