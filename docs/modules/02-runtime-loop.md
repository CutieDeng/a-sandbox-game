# 模块：运行时循环与调度

## 1. 职责
- 固定步模拟、渲染解耦、输入/网络集成。
- 事件总线、定时器、任务调度。
- 保证可复现、可回放、可预测。

## 2. 时间模型
- `tick-rate = 60` TPS；渲染帧率自由。
- 使用单调时钟，`frame-dt` clamp（<= 250ms）。
- 追赶上限：每帧最多补 N 个 tick，避免螺旋死亡。

**核心循环（示意）**：
```
acc += frame-dt
while acc >= tick-dt:
  input-step
  net-recv
  sim-step
  net-send
  acc -= tick-dt
render(alpha = acc/tick-dt)
```

## 3. 时间尺度与暂停
- `time-scale` 支持 0.5x~2.0x。
- 暂停时只允许 UI 渲染与输入。

## 4. 惰性化更新模型
- 组件/字段变更触发 `dirty` 标记。
- 系统只处理 `dirty` 集合或受影响区域。
- 系统间依赖由图结构维护，变更仅传播到依赖系统。

**系统注册（示意）**：
```
(system/register
  #:reads '(pos vel)
  #:writes '(pos)
  #:on '(changed pos vel)
  #:run update-motion)
```

## 5. 事件总线
- 同步事件：同 tick 内完成（输入、伤害、交互）。
- 异步事件：跨帧队列（IO、资源完成）。
- 事件结构必须包含 `tick` 与 `source`。

## 6. 任务调度与后台作业
- IO 与世界生成放入任务队列。
- 任务结果只能在主线程合并。
- 任务调度器提供 `job-budget`，避免抢占模拟帧。

## 7. 确定性要求
- 系统处理顺序固定且可配置。
- 随机数使用可重现 PRNG（按 tick 与 seed）。
- 所有浮点操作在关键路径使用确定性策略（必要时固定精度）。

## 8. 实现细化
- 输入使用双缓冲队列，按 tick 归档。
- 事件总线区分“立即事件”和“延迟事件”。
- 任务调度以预算切片执行，避免单帧过载。
- 追赶逻辑允许丢渲染帧，但绝不丢 tick。

## 9. 深挖：数据结构与流程
- `tick-context` 包含 `tick-id/input/events/random-seed`。
- `dirty-set` 以 `ftree` 或位图缓存存储，按系统分区。
- `event-queue` 分为 `immediate` 与 `deferred` 两段。
- `job-queue` 支持优先级与 budget（最大执行时间）。
- `sim-step` 顺序固定：输入 -> 网络 -> 系统组 -> 事件收敛。

## 10. 风险与难点
- GC 暂停会打断 tick，需监控并限制分配热点。
- 浮点数在不同平台的非确定性导致回放/联机偏差。
- 高负载下“追赶过多 tick”会导致输入延迟。

## 11. 深挖：调度与依赖图
- 系统分组：`input -> movement -> combat -> ecology -> post`。
- 依赖图节点保存读写集，冲突系统不并行。
- `dirty` 传播：字段变更触发依赖系统入队。
- tick 内允许多次系统迭代直到稳定（上限 N 次）。

## 12. 实现步骤
1. 实现 `tick-context` 与输入缓冲。
2. 实现事件总线与任务调度器。
3. 集成网络收发与回放接口。
4. 实现惰性系统调度与依赖图。

## 13. 验证与测试
- 固定步一致性：同 seed 运行结果一致。
- 高负载场景：丢渲染不丢 tick。
- 输入回放：录制输入重放一致。

## 14. 参考与资料
- Gaffer On Games: Fix Your Timestep
- Game Programming Patterns: Game Loop
- Quake/Source 等固定步模拟实践
