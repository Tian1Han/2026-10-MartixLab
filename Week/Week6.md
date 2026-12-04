# 作业提交答题卡\_第六周

### 一、选择题（40 分，每题 4 分）



|题号|1|2|3|4|5|6|7|8|9|10|
|---|---|---|---|---|---|---|---|---|---|---|
|答案|B|C|A|D|B|C|A|D|B|C|



### 二、基础实操（30 分）



#### （a）小规模训练与模型保存（10 分）



实际训练命令：



```PowerShell
.\.venv\Scripts\python.exe scripts/train.py task=go1-slope-platform/rslrl.ppo num_envs=16 algo.max_iterations=60 checkpoint.interval=20 logging.interval=1
```



- 训练是否正常结束：是。完成 60 次 PPO 更新，共采集 23,040 个环境步，终端输出 `Training completed`。

- 本次使用的运行目录：runs\\go1\-slope\-platform\\rslrl\\torch\\ppo\\26\-12\-03\_23\-17\-39\-191241

- 训练终端截图：

![290cd7e9\-427f\-4b1d\-bf2c\-1ff70211c3a2\.png](Appendix/290cd7e9-427f-4b1d-bf2c-1ff70211c3a2.png)

- `checkpoints/latest.pt` 目录截图：runs\\go1\-slope\-platform\\rslrl\\torch\\ppo\\26\-12\-03\_23\-17\-39\-191241\\checkpoints\\latest\.pt

![e188337a\-be27\-4b1b\-8a3f\-1b099cfe7467\.png](Appendix/e188337a-be27-4b1b-8a3f-1b099cfe7467.png)

​    

#### （b）查看一条训练曲线（10 分）



TensorBoard 启动命令：



```PowerShell
.\.venv\Scripts\tensorboard.exe --logdir runs/go1-slope-platform/rslrl/torch/ppo/26-12-03_23-17-39-191241 --port 6008 --host 127.0.0.1
```



- 选中的运行记录／时间戳：26\-12\-03\_23\-17\-39\-191241

- 启动命令或页面截图：

![a1d64f0d\-9670\-41ad\-9556\-8c6c4223a63c\.png](Appendix/a1d64f0d-9670-41ad-9556-8c6c4223a63c.png)

- 曲线名称：`Loss/value`

- 曲线截图：

![b34631ee\-1a47\-42cb\-b4fe\-c7e8c3a391ab\.png](Appendix/b34631ee-1a47-42cb-b4fe-c7e8c3a391ab.png)

- 我的观察（1～2 句话）：`Loss/value` 从首个点约 4\.604 降至最后一个点约 0\.1948，但中间存在明显波动。

    

#### （c）加载模型回放并观察行为（10 分）



实际回放／录制命令：



```PowerShell
.\.venv\Scripts\python.exe scripts/play.py env=go1-slope-platform policy=".\MotrixLab-0.4.0b1\runs\go1-slope-platform\rslrl\torch\ppo\26-11-07_00-55-59-144726\checkpoints\latest.pt" num_envs=1 seed=42 rand_seed=false record_video=true record_seconds=10 record_width=1280 record_height=720
```



- 实际使用的 checkpoint 路径：runs\\go1\-slope\-platform\\rslrl\\torch\\ppo\\26\-12\-03\_23\-17\-39\-191241\\checkpoints\\latest\.pt

- 回放截图或视频：

- 观察到的两个现象（1～2 句话，未完成或无法确认可照实填写）：策略加载成功并进入坡道场景，但这次小规模训练的策略很快失稳，回合频繁自动重置

    

### 三、参数拓展：最大速度改小以后，机器人会怎样？（30 分）



#### （a）参数定位与预测（6 分）



- 实际修改的 `cfg.py` 路径：`motrix_envs/src/motrix_envs/locomotion/go1_slope_platform/cfg.py`

- 配置类与字段：`PlatformTaskCfg.max_speed`

- 配置定义截图：

![image\.png](Appendix/cfg_6.png)

- 实际查看的 `env.py` 路径与函数名：`motrix_envs/src/motrix_envs/locomotion/go1_slope_platform/env.py`，函数名：`Go1SlopePlatformTask._update_goal_commands()`

- 环境读取及使用参数的代码截图：

![image\.png](Appendix/env_6.png)

- 修改前的预测（1～2 句话）：当远离目标、原始平移速度向量长度超过上限时，`max_speed` 从 0\.5 降到 0\.25 会把期望平移速度向量的最大长度从 0\.5 m/s 限制为 0\.25 m/s，方向不变。

    

#### （b）固定输入计算（6 分）



|目标相对位置（m）|原始平移速度 `v_raw`（m/s）|A 组最终指令 `[vx, vy, yaw_rate]`|B 组最终指令 `[vx, vy, yaw_rate]`|
|---|---|---|---|
|`[2.0, 0.0]`|`[1.6, 0.0]`|`[0.5, 0.0, 0.0]`|`[0.25, 0.0, 0.0]`|
|`[0.3, 0.0]`|\`\`\[0\.24, 0\.0\]\`|`[0.24, 0.0, 0.0]`|`[0.24, 0.0, 0.0]`|



- 简单计算过程：

1. 相对位置 `[2.0, 0.0]`：

    - `v_raw = [2.0, 0.0] × 0.8 = [1.6, 0.0] m/s`，`||v_raw||=1.6`。

    - A 组缩放因子 `min(1, 0.5/1.6)=0.3125`，最终为 `[0.5, 0, 0]`。

    - B 组缩放因子 `min(1, 0.25/1.6)=0.15625`，最终为 `[0.25, 0, 0]`。

2. 相对位置 `[0.3, 0.0]`：

    - `v_raw = [0.3, 0.0] × 0.8 = [0.24, 0.0] m/s`，`||v_raw||=0.24`。

    - 目标距离 0\.3 m 大于停止半径 0\.25 m，不触发清零；0\.24 又未超过两组速度上限，因此两组均为 `[0.24, 0, 0]`。

        

- 哪种输入触发最大速度限制，为什么：触发最大速度限制的是 `[2.0, 0.0]`，A、B 两组都触发；`[0.3, 0.0]` 两组都不触发。若目标距离不超过 0\.25 m，则前后、左右和转弯三个指令全部清零。

    

#### （c）A/B 回放与生效证据（12 分）



- A 组实际回放命令：

    

```PowerShell
.\.venv\Scripts\python.exe scripts/play.py env=go1-slope-platform policy=".\MotrixLab-0.4.0b1\runs\go1-slope-platform\rslrl\torch\ppo\26-12-03_23-17-39-191241\checkpoints\latest.pt" num_envs=1 seed=42 rand_seed=false record_video=true record_seconds=10 record_width=1280 record_height=720
```



- B 组实际回放命令：\(仅将 `PlatformTaskCfg.max_speed` 临时改为 0\.25，关闭 A 组进程后，用完全相同的命令重新启动\)

    

```PowerShell
.\.venv\Scripts\python.exe scripts/play.py env=go1-slope-platform policy=".\MotrixLab-0.4.0b1\runs\go1-slope-platform\rslrl\torch\ppo\26-12-03_23-17-39-191241\checkpoints\latest.pt" num_envs=1 seed=42 rand_seed=false record_video=true record_seconds=10 record_width=1280 record_height=720
```



|对比项|A 组|B 组|
|---|---|---|
|checkpoint 完整路径|`.../26-12-03_23-17-39-191241\checkpoints\latest.pt`|同 A 组|
|`max_speed` 配置值（m/s）|0\.5|0\.25|
|终端实际打印值及截图|`[WEEK6_AB] max_speed=0.5`|\`\`\[WEEK6\_AB\] max\_speed=0\.25\`|
|`seed`、`num_envs`、观察时长|`42`、`1`、`10 s`|`42`、`1`、`10 s`|
|其他参数、地形、目标是否保持一致|保持不变<br>|保持不变，仅改 `max_speed`|
|回放截图或视频|[A\_max\_speed\_0\.5\.mp4](Appendix/A_max_speed_0.5.mp4)|[B\_max\_speed\_0\.25\.mp4](Appendix/B_max_speed_0.25.mp4)|
|实际运动现象|很快失稳并重置，未可靠到达坡道|同样很快失稳并重置，肉眼差异不明显|



#### （d）结果解释与恢复（6 分）



- 实际观察到的差异（不明显也可照实填写）：两组都因策略训练步数很少而快速失稳并反复重置，10 秒回放中肉眼无法可靠判断 B 组实际运动速度是否更低。

- 速度上限在什么情况下会改变指令：仅当机器人在停止半径之外且 `||v_raw|| > max_speed` 时，速度向量才会按比例缩小；若原始速度未超过上限，两组指令相同；若进入 `stop_radius`，三个速度指令都直接清零。

- 为什么指令变化不等于机器人实际速度一定减半：这里改变的是给行走策略的期望速度指令上限，不是把机器人真实速度直接写入仿真。

- 是否已恢复 `max_speed=0.5` 并删除临时打印：是。实验后已把 `max_speed` 恢复为 `0.5`，并删除临时 `[WEEK6_AB]` 参数打印。

