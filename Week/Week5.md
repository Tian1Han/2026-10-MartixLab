# 作业提交答题卡\_第五周

### 一、选择题（40 分，每题 4 分）



|题号|1|2|3|4|5|6|7|8|9|10|
|---|---|---|---|---|---|---|---|---|---|---|
|答案|B|C|A|D|B|A|C|D|A|B|



### 二、基础实操：跑通 Go1 平地训练闭环（30 分）



#### （a）小规模训练与模型文件（10 分）



- 我的训练命令：

    

```PowerShell
.\.venv\Scripts\python.exe scripts/train.py task=go1-walk-flat/rslrl.ppo num_envs=16 algo.max_iterations=60 checkpoint.interval=20 logging.interval=1
```



- PPO 更新及正常结束截图：

![810abf1c\-fff2\-4323\-aaa8\-92d0ce587423\.png](Appendix/810abf1c-fff2-4323-aaa8-92d0ce587423.png)

- 本次运行目录：MotrixLab\-0\.4\.0b1\\runs\\go1\-walk\-flat\\rslrl\\torch\\ppo\\26\-11\-22\_20\-17\-42\-663867

- checkpoint 完整路径：\\MotrixLab\-0\.4\.0b1\\runs\\go1\-walk\-flat\\rslrl\\torch\\ppo\\26\-11\-22\_20\-17\-42\-663867\\checkpoints\\latest\.pt

- 运行目录与 `latest.pt` 截图：

![db128c94\-5034\-48dd\-810a\-231f91766f26\.png](Appendix/db128c94-5034-48dd-810a-231f91766f26.png)

​    

#### （b）TensorBoard 曲线（10 分）



- 我的启动命令：

    

```PowerShell
uv run tensorboard --logdir runs/go1-walk-flat
```



- 启动命令或页面截图：

![e3157ade\-0a6d\-48b4\-ae2f\-0aa0339dccf7\.png](Appendix/e3157ade-0a6d-48b4-ae2f-0aa0339dccf7.png)

- 本次运行名称／时间戳：26\-11\-22\_20\-17\-42\-663867

- 选择的指标名称：`Loss/value`

- 曲线截图：

![8766a84f\-1d73\-4b1f\-938a\-69b334f82271\.png](Appendix/8766a84f-1d73-4b1f-938a-69b334f82271.png)

- 一句话观察：`Loss/value` 虽有波动，但从首个点约 0\.0047 总体下降到末点约 0\.0013，说明在这次短训范围内价值估计误差整体减小。

    

#### （c）策略回放与行为观察（10 分）



- 我的回放命令：

    

```Plain Text
..venv\Scripts\python.exe scripts/play.py env=go1-walk-flat policy=".\runs\go1-walk-flat\rslrl\torch\ppo\26-11-07_00-34-52-151333\checkpoints\latest.pt" num_envs=1 seed=0 rand_seed=false record_video=true record_seconds=8 record_width=1280 record_height=720
```



- 实际使用的 checkpoint 路径：\.\\MotrixLab\-0\.4\.0b1\\runs\\go1\-walk\-flat\\rslrl\\torch\\ppo\\26\-11\-07\_00\-34\-52\-151333\\checkpoints\\latest\.pt

- 回放截图或简短视频：

[play\_video\.mp4](Appendix/play_video.mp4)

- 观察到的两个现象：机器人持续做出抬腿／迈步动作，说明策略在尝试产生步态；8 秒内身体有轻微起伏但没有明显摔倒，不过在固定相机中也未观察到显著前移，符合仅进行短训的结果。

    

### 三、参数拓展：动作缩放 A/B 实验（30 分）



#### （a）找到参数并提出预测（6 分）



- cfg 文件、类名与参数位置：文件：`motrix_envs/src/motrix_envs/locomotion/quadruped/go1.py` 类名：`Go1WalkDirectEnvCfg` 位置：`control_config: ControlConfig = ControlConfig(action_scale=0.1)`

- cfg 代码截图：

![83894728\-c42f\-4a3d\-9cc4\-23795f383616\.png](Appendix/83894728-c42f-4a3d-9cc4-23795f383616.png)

- env 文件、方法名与读取位置：

文件：`motrix_envs/src/motrix_envs/locomotion/quadruped/walk_np.py` 

方法：`QuadrupedWalkTask.apply_action()` 

读取位置：第 340 行，`targets = exec_actions * self.cfg.control_config.action_scale + self.default_angles`

- env 代码截图：

![0455f52e\-4a8d\-4ff7\-873e\-d55ca1be061a\.png](Appendix/0455f52e-4a8d-4ff7-873e-d55ca1be061a.png)

- 改动前的一句话预测：在默认角度和 `exec_action` 相同的条件下，把 `action_scale` 从 0\.1 改为 0\.05，会使关节位置目标相对默认角度的偏移变为原来的 一半；但实际运动和行走速度不一定按一半变化。

    

#### （b）定量计算（6 分）



相同输入：默认角度 `0.9 rad`，实际执行动作 `exec_action=0.5`。



|组别|`action_scale`|关节位置目标（rad）|相对默认角度的偏移（rad）|
|---|---|---|---|
|A 组|0\.1|0\.95|\+0\.05|
|B 组|0\.05|0\.925|\+0\.025|



- 计算过程和两组偏移关系：

    A：target = 0\.9 \+ 0\.5 × 0\.1  = 0\.95 rad，偏移 = 0\.05 rad

    B：target = 0\.9 \+ 0\.5 × 0\.05 = 0\.925 rad，偏移 = 0\.025 rad

    0\.025 / 0\.05 = 0\.5，因此 B 组目标偏移是 A 组的一半。

    

#### （c）A/B 回放记录（12 分）



|对照内容|A 组|B 组|
|---|---|---|
|实际 `action_scale`|0\.1|0\.05|
|同一 checkpoint 完整路径|`...\26-11-07_00-34-52-151333\checkpoints\latest.pt`|与 A 组完全相同|
|回放命令、seed、环境数|上述 `play.py` 命令；`seed=0`；`num_envs=1`|同一命令；`seed=0`；`num_envs=1`|
|观察时长|8 秒|8 秒|
|参数生效日志|`[WEEK5_AB] action_scale=0.1`|`[WEEK5_AB] action_scale=0.05`|
|回放画面|[A\_action\_scale\_0\.1\.mp4](Appendix/A_action_scale_0.1.mp4)|[B\_action\_scale\_0\.05\.mp4](Appendix/B_action_scale_0.05.mp4)|
|实际现象 1|持续抬腿迈步，8 秒内未摔倒|同样持续抬腿迈步，8 秒内未摔倒|
|实际现象 2|身体有轻微起伏，未观察到明显前移|身体有轻微起伏，未观察到可靠的速度或稳定性差异|



- 是否完成默认参数恢复和临时日志清理：是。 `go1.py` 已恢复 `action_scale=0.1` 和原始 `spawn_xy_range=4.0`，临时参数打印和固定相机配置均已删除；恢复后 `git status --short` 无输出。

    

#### （d）解释结果（6 分）



我的结论（2～3 句话，结合预测、观察、目标偏移与实际运动，以及固定策略干预和重新训练的区别）：

实际观察只能确认两组都在尝试迈步且 8 秒内未摔倒，肉眼差异不明显；但参数日志与公式计算明确确认 B 组的位置目标偏移由 0\.05 rad 降为 0\.025 rad，与改动前“偏移减半”的预测一致。位置目标还要经过关节控制器、机器人动力学、接触和闭环策略反馈，因此目标偏移减半不代表实际关节位移或行走速度也严格减半。若要比较重训效果，应从头训练两组并控制种子、步数和其余配置，再进行多回合统计。

