# 模块：Vulkan 渲染

## 1. 职责
- 2D 世界渲染、UI 渲染、光照与后处理。
- 高效批处理与资源生命周期管理。

## 2. 渲染模型
- 统一 SpriteBatch + 实例化四边形。
- 图集管理材质，按材质/层级排序。
- 渲染与模拟解耦，仅插值显示。

## 3. Vulkan 初始化
- GLFW 创建 Surface。
- Swapchain 默认三缓冲，优先 mailbox。
- 统一渲染管线：Sprite、Lighting、Post。

## 4. 资源管理
- 纹理、缓冲、描述符统一由资源管理器创建。
- 上传使用 staging buffer，分帧提交。
- 安全帧延迟释放，避免 GPU 使用中的资源被销毁。

## 5. 批处理与性能
- 每帧构建实例缓冲，避免频繁重建管线。
- Pipeline/Descriptor 预编译与缓存。
- 图集增量更新，避免全量重打包。

## 6. UI 渲染
- UI 独立渲染层，先处理输入再下发世界交互。
- 字体使用 SDF 或图集缓存，减少动态重建。

## 7. 调试与统计
- GPU 时间戳、帧耗时、draw-call 统计。
- RenderDoc 标记用于帧分析。

## 8. 实现细化
- 统一 RenderPass：世界层、光照层、UI 层。
- Descriptor Set 按帧分配，避免同步瓶颈。
- Sprite 实例缓冲采用 ring buffer，减少映射开销。
- 渲染状态切换按材质分组，减少 pipeline 切换。

## 9. 深挖：资源与同步
- `frame-context` 包含 `cmd-buf/fence/descriptor-pool`。
- 资源上传走 `staging`，由传输队列提交。
- swapchain 重建时重建 framebuffer + depth 资源。
- UI 使用独立管线避免状态污染。

## 10. 风险与难点
- Vulkan 同步复杂（fence/semaphore/buffer barrier）。
- Swapchain 重建会触发资源重建与引用失效。
- 显卡驱动差异会影响表现与稳定性。

## 11. 深挖：渲染资源生命周期
- 资源状态：`created -> uploaded -> in-use -> pending-free -> freed`。
- 每帧记录 GPU 使用的资源列表，释放在安全帧后执行。
- 纹理图集支持增量扩展，超限时重建并迁移坐标。

## 12. 实现步骤
1. 完成 Vulkan 实例/设备/队列创建。
2. 构建 swapchain 与主 RenderPass。
3. 实现 SpriteBatch 与实例化缓冲。
4. 集成 UI 渲染与字体缓存。

## 13. 验证与测试
- swapchain 重建压力测试。
- 实例缓冲峰值容量测试。
- 多分辨率适配与帧率稳定性。

## 14. 参考与资料
- Vulkan Specification（Khronos）
- Vulkan Samples（Khronos）
- vkguide.dev / Sascha Willems 示例
