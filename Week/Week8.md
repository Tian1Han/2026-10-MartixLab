# 作业提交答题卡\_第八周

## 一、到达 2026 平台（60 分）



- 我的训练命令：

```PowerShell
.\.venv\Scripts\python.exe -u scripts\arena_zero.py train --env vbot_navigation_section01 --train-backend torch --num-envs 1024 --seed 42 --max-env-steps 15360000 --checkpoint-interval 1000
```

- 训练截图：

![image_8\.png](Appendix/image_8.png)

- 自己训练的 checkpoint :runs/vbot\_navigation\_section01/26\-12\-14\_18\-21\-07\-977985\_PPO/checkpoints/agent\_15000\.pt

- 我的回放命令：

```PowerShell
.\.venv\Scripts\python.exe -u scripts\arena_zero.py play --env vbot_navigation_section01 --policy runs/vbot_navigation_section01/26-12-14_18-21-07-977985_PPO/checkpoints/agent_15000.pt --num-envs 384 --seed 0 --render=false --max-play-steps 2600 *> output/arena_zero/evidence/play.log
.\.venv\Scripts\python.exe scripts\arena_movie.py output/arena_zero/evidence/run_21.npy output/Arena_S1_from_zero/evidence/START_2026.mp4
```

- 从 START 到 2026 平台的连续视频：

[START\_2026\.mp4](Appendix/START_2026.mp4)

- 结果与一项调整（2～3 句话）：VBot 从 START 出发，穿过坑洼区并爬上斜坡，在第 1861 个控制步到达 2026 平台，所选回合未见摔倒或越界。初次回放时机器人在坡道下段停滞，我在保持网络权重不变的情况下，调整了地形预览范围、坡段前进指令和关节动作偏移。

    

### 二、路点得分后到达平台（40 分）



- 实际进入的得分区：坑洼区域的中央笑脸，随后是 GO 斜坡中间的红包标记。

- 得分／收集状态记录，或进入记录与视频时间点：时间按控制步数乘以 0\.01 秒换算。下表记录的是本地路点进入事件:

- 连续回放视频：

[START\_2026\.mp4](Appendix/START_2026.mp4)

- 有效进入判定与目标切换说明（2～3 句话）：将中央笑脸和 GO 红包的平面坐标分别设为 \(0, 0\) 和 \(0, 4\.4\)，用机身到标记中心的水平距离不超过 0\.30 m 作为本地进入判据。每次满足条件时，环境记录 ENTRY 并推进路点索引，最后进入 \(0, 7\.8\) 周围 0\.45 m 范围触发终点。



