# 模块：平台接口与基础依赖

## 1. 职责与边界
- 统一封装 Vulkan / GLFW / OpenAL / 时间 / 文件系统 / 日志。
- 业务系统只允许依赖 `engine/platform/api.rkt`。
- 任何 FFI 调用必须在平台层完成，不可越层调用。

## 2. 模块结构
- `engine/platform/api.rkt`：统一导出接口（唯一对外入口）。
- `engine/platform/vulkan-ffi.rkt`：Vulkan 动态装载与软绑定。
- `engine/platform/glfw.rkt`：窗口与输入采集。
- `engine/platform/openal.rkt`：音频设备与混音。

## 3. 接口规范
- 返回值统一 `(ok v)` / `(err code msg)`。
- `err` 必须含错误码与稳定可读的错误说明。
- 资源创建/释放必须在同一层完成，禁止跨层释放。

## 4. 线程与调用约束
- GLFW 初始化、窗口创建、输入轮询必须在主线程。
- Vulkan 资源创建与渲染提交在渲染线程。
- 音频更新在音频线程或固定周期回调。

## 5. 数据结构约定（示意）
```
(platform-config
  (app-name "sandbox-survival")
  (debug? #t)
  (data-root "assets/")
  (log-level 'info))

(window-desc
  (title "Sandbox")
  (width 1280)
  (height 720)
  (vsync? #t))
```

## 6. 统一 API（示意）
```
(platform-init cfg) -> (ok platform)
(platform-shutdown platform) -> void

(window-create platform desc) -> (ok window)
(window-should-close? window) -> boolean
(window-swap-buffers window) -> void

(input-poll platform) -> input-state
(input-key-down? input-state key) -> boolean
(input-mouse-pos input-state) -> (values x y)

(time-now-us) -> exact-integer
(time-sleep-us n) -> void

(fs-read-bytes path) -> (ok bytes)
(fs-write-bytes path bytes) -> (ok void)

(audio-open cfg) -> (ok audio)
(audio-play audio sound-id) -> void
(audio-update audio dt) -> void

(log-info msg) / (log-warn msg) / (log-error msg)
```

## 7. Vulkan 软绑定要点
- 动态库加载失败必须退化为清晰错误提示。
- 缓存 Dispatch Table，避免频繁符号查询。
- 资源泄漏与未释放统计在 debug 下启用。

## 8. 实现细化
- 统一错误码枚举（平台/渲染/音频/文件系统）。
- 资源句柄使用 `id + generation` 防止悬空引用。
- Vulkan swapchain 重建由平台层统一触发并通知渲染层。
- 输入事件在平台层归一化为统一结构（键位/鼠标/手柄）。

## 9. 深挖：接口与数据结构
- 句柄表：`(handle-table type -> vector)`，配合 `generation` 校验。
- Vulkan 设备上下文包含 `instance/device/queues/allocator`。
- GLFW 事件统一映射到 `(input-event type code value time)`。
- OpenAL 资源表区分 `buffer` 与 `source`，支持池化复用。
- 错误码规范：`PLAT_*`/`VK_*`/`AL_*`/`FS_*` 前缀。

## 10. 风险与难点
- FFI 资源生命周期与线程安全控制不当会导致崩溃。
- Vulkan WSI 在不同平台差异明显，swapchain 重建复杂。
- OpenAL 设备枚举与热插拔在不同系统行为不一致。

## 11. 深挖：接口状态机
- `platform-init` 只能调用一次；状态机：`uninitialized -> ready -> shutdown`。
- 窗口状态机：`created -> visible -> minimized -> closed`。
- Vulkan 状态机：`instance -> device -> swapchain -> render-ready`。
- 任何 API 进入错误状态必须返回 `err` 并记录日志。

## 12. 实现步骤
1. 定义错误码与句柄表基础结构。
2. 完成 GLFW 初始化与窗口/输入抽象。
3. 完成 Vulkan 软绑定与设备创建。
4. 接入 OpenAL 设备与基础播放。
5. 统一 `platform-init`/`shutdown` 生命周期。

## 13. 验证与测试
- 独立启动测试：窗口创建/关闭/输入回调。
- Vulkan swapchain 重建测试（窗口缩放/最小化）。
- OpenAL 播放/停止/设备切换测试。

## 14. 参考与资料
- Vulkan Specification（Khronos）
- GLFW 官方文档与示例
- OpenAL Soft 文档与源码
- Vulkan Samples（Khronos）
