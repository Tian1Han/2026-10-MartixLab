# 作业提交答题卡\_第七周

### 一、路点导航基础知识（40 分）



选择题（每题 4 分）



|题号|1|2|3|4|5|6|7|8|9|10|
|---|---|---|---|---|---|---|---|---|---|---|
|答案|B|D|A|C|B|A|D|C|A|D|



---



### 二、基础实操：跑通一次路点导航训练闭环（30 分）



#### \(a\) 小规模训练与模型保存（10 分）



- 我的训练命令：

    

```Plain Text
.\.venv\Scripts\python.exe scripts/train.py task=go1-waypoint-flat/rslrl.ppo num_envs=16 algo.max_iterations=60 checkpoint.interval=20 logging.interval=1
```



- 我的运行目录：runs/go1\-waypoint\-flat/rslrl/torch/ppo/26\-12\-04\_11\-56\-45\-342695

- 我的 checkpoint 路径：\\MotrixLab\-0\.4\.0b1\\runs\\go1\-waypoint\-flat\\rslrl\\torch\\ppo\\26\-12\-04\_11\-56\-45\-342695\\checkpoints\\latest\.pt

- 终端训练截图：

![2b46826d\-946a\-4913\-aa77\-6a7597af342e\.png](Appendix/2b46826d-946a-4913-aa77-6a7597af342e.png)

- 包含 `checkpoints/latest.pt` 的目录截图：

![010e81ed\-f69a\-4e91\-91e4\-da1cd695580d\.png](Appendix/010e81ed-f69a-4e91-91e4-da1cd695580d.png)

​    

#### \(b\) TensorBoard 曲线观察（10 分）



- 我的 TensorBoard 命令：

    

```PowerShell
.\.venv\Scripts\tensorboard.exe --logdir runs/go1-waypoint-flat/rslrl/torch/ppo/26-12-04_11-56-45-342695 --port 6009 --host 127.0.0.1
```



- 选择的运行记录：26\-12\-04\_11\-56\-45\-342695

- 启动命令或页面截图：

![a3763c72\-3d79\-474e\-995f\-9959e06b9d4a\.png](Appendix/a3763c72-3d79-474e-995f-9959e06b9d4a.png)

- 曲线指标名称：`Loss/value`

- 曲线截图：

![74bd0bfa\-b8ee\-4ecd\-acd5\-fe0b51828e18\.png](Appendix/74bd0bfa-b8ee-4ecd-acd5-fe0b51828e18.png)

- 1～2 句话观察结论：`Loss/value` 首个点约为 0\.01237，最后一个点约为 0\.004531，整体有所下降但仍有波动。

    

#### \(c\) 策略回放与行为观察（10 分）



- 我的回放命令：

    

```PowerShell
.\.venv\Scripts\python.exe scripts/play.py env=go1-waypoint-flat policy=".\MotrixLab-0.4.0b1\runs\go1-waypoint-flat\rslrl\torch\ppo\26-12-04_11-56-45-342695\checkpoints\latest.pt" num_envs=1 seed=42 rand_seed=false record_video=true record_seconds=15 record_width=1280 record_height=720
```



- 实际使用的 checkpoint 路径：\\MotrixLab\-0\.4\.0b1\\runs\\go1\-waypoint\-flat\\rslrl\\torch\\ppo\\26\-12\-04\_11\-56\-45\-342695\\checkpoints\\latest\.pt

- 回放窗口截图或视频：

![image\.png](Appendix/play_7.png)

- 观察到的两个现象（1～2 句话）：模型成功加载并进入平地仿真，但短训策略主要停留在初始区域并伴有小幅姿态/关节动作；15 秒内未明显向 A 推进。

    

---



### 三、参数拓展：减速半径 A/B 实验（30 分）



#### （a）参数定位与改前预测（6 分）



- cfg 的实际文件路径、类名和字段：`motrix_envs/src/motrix_envs/locomotion/go1_waypoint/cfg.py`，`WaypointTaskCfg.slow_radius`。

- env 读取并传入参数的位置：`motrix_envs/src/motrix_envs/locomotion/go1_waypoint/env.py`，`Go1WaypointFlatTask._update_goal_commands()` 中读取 `task = self.cfg.task`，随后显式传入 `slow_radius=task.slow_radius`。

- logic 使用参数的位置：`motrix_envs/src/motrix_envs/locomotion/go1_waypoint/logic.py`，`command_from_target()` 中执行 `approach_factor = clip(distance / slow_radius, 0, 1)`。

- 调用关系代码截图：

cfg 代码截图：

![image\.png](Appendix/cfg_7.png)

env 调用关系截图：

![image\.png](Appendix/env_7.png)

logic 计算截图：

![image\.png](Appendix/logic_7.png)





- 我的改前预测：把 `slow_radius` 从 0\.8 m 增大为 1\.6 m 后，机器人会在离当前目标更远的位置开始减小平移速度指令；同一目标距离下 B 组的 `approach_factor` 通常更小。

    

#### （b）固定输入的小计算（6 分）



|项目|A 组：`slow_radius=0.8`|B 组：`slow_radius=1.6`|
|---|---|---|
|接近系数及计算过程|`clip(0.4/0.8,0,1)=0.5`|`clip(0.4/1.6,0,1)=0.25`|
|前进速度指令及计算过程|`clip(0.8×0.4,-0.6,0.6)=0.32 m/s`，`0.32×1×0.5=0.16 m/s`|`clip(0.8×0.4,-0.6,0.6)=0.32 m/s，0.32×1×0.25=0.08 m/s`|



#### （c）A/B 回放证据（12 分）



- 参数修改前后截图：

![image\.png](Appendix/AB_log2_7.png)

- 两组实际执行的回放命令（相同可只写一次）：

    

```Plain Text
.\.venv\Scripts\python.exe scripts/play.py env=go1-waypoint-flat policy=".\MotrixLab-0.4.0b1\runs\go1-waypoint-flat\rslrl\torch\ppo\26-12-04_11-56-45-342695\checkpoints\latest.pt" num_envs=1 seed=42 rand_seed=false record_video=true record_seconds=15 record_width=1280 record_height=720
```



|项目|A 组|B 组|
|---|---|---|
|同一 checkpoint 路径|`.../26-12-04_11-56-45-342695/checkpoints/latest.pt`|`.../26-12-04_11-56-45-342695/checkpoints/latest.pt`|
|种子、环境数、观察时长|`seed=42`、`num_envs=1`、15 s|`seed=42`、`num_envs=1`、15 s|
|环境打印的 `slow_radius`|`[slow-radius-check] 0.8`|`[slow-radius-check] 1.6`|
|实际行为观察|主要停留在初始区域，小幅动作，未明显到达 A|与 A 的肉眼差异不明显，同样未明显到达 A|



- A 组参数日志：

![image\.png](Appendix/AB_log1_7.png)

- A 组回放画面：

[A\_slow\_radius\_0\.8\.mp4](Appendix/A_slow_radius_0.8.mp4)



- B 组参数日志：

![image\.png](Appendix/AB_log1_7.png)

- B 组回放画面：

    [B\_slow\_radius\_1\.6\.mp4](Appendix/B_slow_radius_1.6.mp4)

    

#### （d）结果解释（6 分）



- A/B 差异、与预测是否一致；差异不明显时的说明：本次短训策略没有明显走近 A，两个 15 秒视频中的肉眼差异不明显。不过参数日志确认 0\.8/1\.6 均已进入环境，固定输入计算也证明在距离 0\.4 m 时指令会从 0\.16 m/s 降为 0\.08 m/s，直接影响符合预测。

- 速度指令变小，是否表示实际速度必然按同比例变小？原因：否。这里改变的是传给 Actor 的期望速度指令；真实速度还由策略响应、关节动作、接触、惯性、姿态和跟踪误差共同决定，关系并非简单线性。

- 只改 logic 的函数默认值而不改 cfg、保留 env 显式传参，是否生效？原因：在 cfg 保持 0\.8 且 env 继续显式调用 `slow_radius=task.slow_radius` 时不会采用新的函数默认值，因为显式实参会覆盖形参默认值。

- 实验后是否恢复 `slow_radius=0.8` 并删除临时打印：是，`WaypointTaskCfg.slow_radius` 已恢复为 `0.8`，`[slow-radius-check]` 临时打印已删除。



