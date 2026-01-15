# 设计细节：Racket + Vulkan 沙盒生存游戏

> 本文档在 `game-design.md` 基础上展开，明确模块边界、接口规范、数据与运行模型。

## 模块文档索引
- `docs/modules/01-platform-interface.md`：平台接口与基础依赖
- `docs/modules/02-runtime-loop.md`：运行时循环与调度
- `docs/modules/03-data-persistence.md`：数据驱动与持久化
- `docs/modules/04-spatial-navigation.md`：空间索引与导航
- `docs/modules/05-rendering-vulkan.md`：Vulkan 渲染
- `docs/modules/06-world-generation.md`：世界生成与存储
- `docs/modules/07-gameplay-systems.md`：生存、战斗、建造与交互
- `docs/modules/08-ecology-ai.md`：生态系统与 AI
- `docs/modules/09-networking.md`：联机与同步
- `docs/modules/10-society-culture.md`：社会系统与文明
- `docs/modules/11-audio-music.md`：音频与音乐系统

## 1. 目标与范围
- 发布级体验，内容规模丰富、可扩展。
- 2D 俯视视角；跨平台 Win/macOS/Linux。
- 联机支持 P2P/LAN，16 人以内。
- 无限世界：分块流式加载 + 持久化改动层。

## 2. 设计原则
- **数据优先**：游戏逻辑、资源与平衡通过数据驱动。
- **确定性模拟**：Host 权威逻辑必须在 tick 内确定一致。
- **可扩展性**：所有核心系统预留扩展点（mod 优先）。
- **性能可控**：惰性更新、局部扫描、严格内存预算。
- **工程约束**：统一平台接口层，禁止直接调用 FFI。

## 3. 模块分层与接口规范（必须遵守）

### 3.1 统一接口层（`engine/platform/api.rkt`）
**性质**：唯一允许被“业务系统”依赖的基础层入口。

**规范**：
- 任何系统不得直接引用 `vulkan-ffi.rkt` / `glfw.rkt` / `openal.rkt`。
- 资源句柄必须由接口层创建与销毁，不允许越层释放。
- 所有接口返回 `(ok v)` / `(err code msg)` 结构，禁止抛异常泄漏到上层。
- 线程约束：渲染相关接口仅可在渲染线程调用；窗口输入在主线程轮询。

**建议导出接口（示意）**：
```
(platform-init cfg) -> (ok platform)
(platform-shutdown platform) -> void

(window-create platform desc) -> (ok window)
(window-should-close? window) -> boolean
(window-swap-buffers window) -> void

(input-poll platform) -> input-state
(input-key-down? input-state key) -> boolean
(input-mouse-pos input-state) -> (values x y)

(time-now-us) -> exact-integer ; 微秒
(time-sleep-us n) -> void

(fs-read-bytes path) -> (ok bytes)
(fs-write-bytes path bytes) -> (ok void)

(log-info msg) / (log-warn msg) / (log-error msg)
```

### 3.2 Vulkan 软绑定层（`engine/platform/vulkan-ffi.rkt`）
**性质**：动态装载 Vulkan 动态库与符号表，提供“软绑定”。

**规范**：
- 初始化时检测 Vulkan 版本、扩展支持并缓存 Dispatch Table。
- 所有 Vulkan 句柄生命周期必须显式 `create/destroy` 配对。
- 必须提供资源泄漏统计（debug build）。

**建议接口（示意）**：
```
(vk-init) -> (ok vk-ctx)
(vk-create-instance cfg) -> (ok instance)
(vk-create-device instance cfg) -> (ok device)
(vk-create-swapchain device cfg) -> (ok swapchain)
(vk-submit device cmd-bufs) -> (ok void)
(vk-present swapchain) -> (ok void)
```

### 3.3 GLFW 后端（`engine/platform/glfw.rkt`）
**性质**：窗口系统与输入事件收集。

**规范**：
- GLFW 初始化与终止只能在主线程。
- 必须支持创建 Vulkan Surface。

### 3.4 OpenAL 后端（`engine/platform/openal.rkt`）
**性质**：音频设备与缓冲管理。

**规范**：
- 音频更新采用单独线程或定时更新函数。
- 必须支持流式音频与短音效缓冲混合。

### 3.5 基础设施模块
- `engine/runtime/time.rkt`：时间尺度与 tick 计数器。
- `engine/runtime/fs.rkt`：统一文件系统 API。
- `engine/runtime/task.rkt`：异步任务与 IO 调度。
- `engine/runtime/log.rkt`：日志与性能统计。

### 3.6 启动与初始化阶段规范
**性质**：规定引擎与 Mod 的加载顺序，保证可重复与可调试。

**规范**：
- 启动阶段必须严格顺序执行，不可跳过。
- 每个阶段完成后记录时间与状态，便于调试回放。
- Mod 覆盖仅允许发生在“基础资源加载”之后、“运行时缓存构建”之前。

**阶段定义**：
1. 配置与日志初始化（命令行、配置文件、日志系统）。
2. 平台初始化（GLFW/OpenAL/Vulkan），创建主窗口与音频设备。
3. 运行时核心初始化（时间、任务调度、事件总线、资源注册表）。
4. 载入基础数据与资源（原版 `data/` 与 `assets/`）。
5. 预留 Mod 阶段：启动引导将 Mod 模块列表传入运行时（当前不实现加载，仅记录接口）。
6. 构建运行时缓存（图集、动画、AI 图、配方索引）。
7. 网络初始化（Host/Client 会话建立）。
8. 世界加载/生成与玩家生成，进入主循环。

## 4. 引擎循环与时间控制

### 4.1 固定步模拟
- `tick-rate` 固定为 60 TPS（可配置，但默认 60）。
- 使用 `accumulator` 累加真实时间。
- 只使用单调时钟；`frame-dt` 必须 clamp（如不超过 250ms）。

**伪代码**：
```
acc += frame-dt
while acc >= tick-dt:
  sim-step()
  acc -= tick-dt
render(alpha = acc/tick-dt)
```

### 4.2 时间尺度
- 统一 `time-scale` 参数支持调速（0.5x~2.0x）。
- 支持暂停（`time-scale=0`），暂停时仍可渲染 UI。
- Catch-up 上限避免“螺旋死亡”（最多追赶 N tick）。

### 4.3 联机时间一致性
- Host tick 作为权威。
- Client 使用 tick 时间戳进行预测与纠错。

### 4.4 时间控制关键点
- 使用单调时钟 + 平滑滤波，避免系统时间跳变。
- 渲染帧率与模拟 tick 解耦；渲染仅插值，不推进逻辑。
- 当负载过高时丢弃渲染帧，保持逻辑 tick 连续。
- 网络抖动时以 tick 对齐，客户端用预测时钟吸收延迟。

## 5. 数据驱动与持久化（`cutie-ftree`）

### 5.1 数据格式
- S-expression / rktd 配置：实体、配方、AI、地图规则。
- 禁止 JSON，统一使用 Racket datum 文件。
- 数据 schema 带版本字段，加载器负责兼容/迁移。
- 数据热重载：变更后重新生成对应 ECS/系统缓存。

### 5.2 持久化策略
- 状态以 `ftree` 保存快照与增量差异。
- 世界修改记录写入增量层；定期合并快照。

## 6. 逻辑架构：ECS 与惰性化方案

### 6.1 选型原则
- ECS 在“全量遍历”场景性能可能不佳。
- 优先使用“惰性+增量”的更新模型。

### 6.2 惰性更新机制（推荐）
- **变更驱动**：组件变更时触发系统或标记 dirty。
- **查询缓存**：系统只在依赖变更时更新结果。
- **依赖图**：将系统依赖的组件字段建立依赖表。

**系统注册示意**：
```
(system/register
  #:reads '(pos vel)
  #:writes '(pos)
  #:on '(changed pos vel)
  #:run update-motion)
```

### 6.3 ECS 作为兼容层
- 若仍保留 ECS，可将其作为“组件存储与查询缓存”的实现细节。
- 关键点：避免全表扫描，仅处理 dirty entity 或区域内实体。

## 7. 空间索引与区域扫描

### 7.1 统一索引接口
```
(spatial-create type options) -> index
(spatial-insert! index eid aabb)
(spatial-update! index eid aabb)
(spatial-query index aabb) -> (list eid)
(spatial-remove! index eid)
```

### 7.2 R-tree（默认）
- 自适应能力强，适合密度变化大的世界。
- 用于实体、触发器、AI 感知范围查询。

### 7.3 四叉树（可选）
- 需要支持“自适应范围”：动态分裂/合并。
- 建议使用 Loose Quadtree 降低边界抖动。

### 7.4 碰撞与导航
- 静态阻挡：tile 碰撞网格；动态阻挡：实体 AABB/圆形。
- 广义相交使用 R-tree 查询，窄相交使用 tile 栅格与分段检测。
- 寻路：A* + 局部避障，按 chunk 缓存路径与导航权重。
- 移动解析采用分步推进，保证确定性与可复现。

## 8. Vulkan 渲染实现细节

### 8.1 2D 批渲染
- 统一 SpriteBatch + Instance Buffer。
- 图集 + 排序（材质/层级）。

### 8.2 资源生命周期
- 纹理、缓冲、描述符均需要统一资源管理器。
- 资源销毁在安全帧内延迟释放。

### 8.3 渲染管线与批处理要点
- Descriptor/Pipeline 预编译与缓存，避免运行时创建。
- 资源上传走 staging buffer，分帧提交以避免卡顿。
- 2D 光照使用 tile 光照贴图 + 后处理合成。
- 图集增量更新，避免全量重建。

### 8.4 UI 渲染与输入
- UI 使用独立渲染层，保证与世界渲染解耦。
- 输入先进入 UI 层，再按需转发给世界交互。
- 字体使用 SDF 或图集缓存，减少动态重建。

## 9. 世界生成与无限地图

### 9.1 Chunk 与层次
- Chunk 尺寸固定为 64x64 tiles。
- Chunk 坐标为 64-bit 有符号整数。
- 基础层：由种子生成；改动层：玩家修改。

### 9.2 流式加载
- 以玩家为中心按半径加载。
- IO 线程异步加载，主线程只合并结果。

### 9.3 世界生成细节
- 使用温度/湿度噪声层定义生物群系分布。
- 每个 chunk 只依赖世界种子与坐标，保证确定性。
- 关键地标按最小间距生成，避免密集堆叠。

### 9.4 存档与版本化
- Chunk 改动层带版本号与校验和。
- 旧版本存档通过迁移器升级到新 schema。
- 存档支持压缩与分片写入。

## 10. 生存与环境系统

### 10.1 数值更新
- 统一 tick 更新：基础衰减 + 环境修正 + 状态修正。
- 数值上限/下限触发事件（如濒死/癫狂）。

### 10.2 环境采样
- 基于 tile 的温度/湿度/光照场，支持区域缓存。
- 昼夜/季节驱动全局偏移，局部区域叠加微气候。

### 10.3 状态效果
- BUFF/DEBUFF 数据驱动配置，支持叠加与独占规则。
- 状态变化通过事件总线通知。

### 10.4 战斗与伤害
- 伤害类型与抗性数据驱动配置。
- 攻击盒/碰撞检测使用确定性顺序执行。

## 11. 建造与制作

### 11.1 配方与科技
- 配方图谱使用有向图表示，支持前置条件与解锁。
- 工作站定义可用配方类别与效率加成。

### 11.2 建造
- 网格对齐放置，最小单位默认 0.25 tile（可配置）。
- 结构耐久与维修工具；建造/拆除产生资源返还。
- 放置需进行碰撞检测与权限验证（联机）。

### 11.3 物品与背包
- 物品支持堆叠、耐久、重量/体积限制。
- 容器允许过滤与自动整理规则。
- 装备槽与属性加成完全数据驱动。

### 11.4 采集与交互
- 交互请求通过事件总线进入判定流程。
- 采集使用进度条 + 可中断动作，便于联机同步。

## 12. 高级生态系统（自稳定与收益路径）

### 12.1 生态参数抽象
- **资源再生率**、**繁殖率**、**捕食压力**、**迁徙触发**、**气候耐受**。
- 所有参数可被环境与玩家行为影响。

### 12.2 自稳定机制
- 使用“反馈回路”保持生态平衡：
  - 资源过低 → 繁殖下降 → 捕食者减少 → 资源恢复。
  - 气候异常 → 迁徙/休眠 → 系统恢复。

### 12.3 超额收益路径（引导式机制）
- 设计“可推演的生态策略”，让玩家通过理解生态规律获得超额收益：
  - 环境调控（火烧/灌溉/隔离）改变资源上限。
  - 捕食者引导制造“收割窗口”。
  - 建立资源循环链（饲养—加工—回收）。

### 12.4 生物设计风格
- 参考经典影视剧中的原型（外观、行为、能力），但保持原创组合与数值差异。
- 目的：降低学习成本，提高记忆点与趣味性。

### 12.5 生态监测与调参
- 定期采样资源量、繁殖率、死亡率等指标。
- 异常偏移触发事件或数值回调，维持稳定区间。

## 13. AI 系统

### 13.1 感知与记忆
- 感知范围通过 R-tree 查询；支持视距/听觉/气味。
- 黑板记录目标与短期记忆，设置 TTL。

### 13.2 路径与运动
- A* 路径搜索 + 方向代价，按 chunk 缓存路径。
- 局部避障使用 steering，避免拥挤与卡死。

### 13.3 行为编排
- 行为树/GOAP 节点数据化，可热更新。
- AI 逻辑只依赖统一接口层。

## 14. 联机（P2P/LAN）

### 14.1 接口规范
**性质**：统一网络层 API，屏蔽 UDP 细节。

**规范**：
- 所有网络消息必须携带 `session-id` 与 `tick`。
- 发送接口必须支持可靠/不可靠通道选择。
- 接收必须按 tick 排序并产出可回放事件。

**建议接口（示意）**：
```
(net-init cfg) -> (ok net)
(net-host net cfg) -> (ok session)
(net-join net addr) -> (ok session)
(net-poll net) -> (list msg)
(net-send net channel msg) -> void
(net-step net tick) -> void
(net-close net) -> void
```

### 14.2 权威模型
- Host 负责模拟与判定，客户端仅上行输入。
- 仅局域网/直连，不做 NAT 穿透。

### 14.3 同步策略
- 定期快照 + 高频 delta。
- 使用 `ftree` 快照生成差异包。

### 14.4 传输与可靠层
- 优先 UDP，封装可靠通道（ACK/重传/有序/分片）。
- 重要事件走可靠通道；高频状态走不可靠通道。
- LAN 可选 TCP 作为降级通道（调试/兼容）。

### 14.5 断线重连
- 客户端持有 `session-token` 与最近确认 tick。
- 重连后请求快照 + delta 补齐，恢复到最新 tick。
- Host 保留短期快照缓存（例如最近 30s）。

### 14.6 预测与回滚
- 客户端本地预测，收到权威状态后回滚修正。

### 14.7 消息类型
- 输入、快照、delta、事件、聊天、心跳。
- 事件类消息默认走可靠通道。

### 14.8 压缩与版本
- 使用二进制协议 + varint/bit-pack 压缩。
- 消息包含协议版本与兼容策略。

## 15. Mod 系统（预留设计，当前不实现）

### 15.1 Mod 抽象类与注册
**性质**：Mod 为 Racket 代码，继承抽象基类 `mod%`，由运行时实例化并注册。

**规范**：
- 当前阶段不实现加载，仅保留接口与规范；启动引导负责提供 Mod 模块列表。
- Mod 模块必须导出 `mod-class`（`mod%` 子类）。
- 模块加载阶段禁止副作用；只允许声明与类定义。
- Mod 逻辑必须通过 `mod/api.rkt` 注册扩展点。

**最小生命周期接口（示意）**：
```
(on-load this ctx) -> void
(on-unload this ctx) -> void
(on-tick this ctx dt) -> void
(on-event this ctx evt) -> void
```

### 15.2 元信息与接口声明
**性质**：运行时需要在实例化前获得 Mod 元信息与接口声明。

**规范**：
- Mod 模块必须导出 `mod-info`（纯 datum）。
- `mod-info` 作为运行时元信息入口，用于描述子类能力与接口声明。
- `mod-info` 至少包含 `id`/`version`/`deps`/`exports`/`overrides`/`hooks`。
- 推荐使用 `define-mod` 宏同时生成 `mod-info` 与 `mod-class`。

**示意**：
```
(define-mod
  #:id "wildlife-plus"
  #:version "0.1.0"
  #:deps '("base")
  #:exports '(entity recipe biome ai)
  #:overrides '((assets replace) (recipes merge))
  #:hooks '(on-tick on-event)
  (class mod% ...))
```

### 15.3 接口合并与回退
- 合并规则由细粒度接口声明驱动（如 `assets/tiles/audio` + `replace/merge/append`）。
- 若冲突无法解（同一键多来源且无合并策略），回退该接口变更并记录日志。
- 不使用优先级；依赖解析仅用于加载顺序。

### 15.4 Mod 结构
- 入口模块由启动引导提供（路径/模块名均可），不固定文件名。
- `data/` 使用 Racket datum（`.rktd` 等），`scripts/` 为 Racket 模块。

### 15.5 扩展点
- 注册实体/配方/事件/AI 节点/地图规则。
- 允许覆盖默认资源（需接口声明与冲突日志）。

### 15.6 数据文件规范
- Mod 数据文件必须是 Racket datum（`.rktd` 或自定义扩展）。
- 不允许 JSON 或其他外部序列化格式。

### 15.7 安全策略
- 不使用 `racket/sandbox`；需通过 API 约束控制行为。

## 16. 工具与调试
- 热重载资源、脚本。
- 内置调试 UI：FPS、Tick、内存、Chunk 列表。
- 生态参数可视化与平衡验证工具。
- 性能预算与采样：CPU/GPU 采样、GC 统计、帧时间分解。

## 17. 构建与发布
- 各平台打包 Vulkan/GLFW/OpenAL 动态库。
- 提供 Host-only 包用于 LAN 服务器。

## 18. 待确认问题
- 暂无。
