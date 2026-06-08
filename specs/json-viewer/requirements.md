# JsonLens 需求规格 (EARS)

> 产品定位：拖拽即用的 JSON 树形浏览器，支持 10MB+ 大文件，完全离线
> 目标用户：处理 API 响应、配置文件、日志数据的后端/全栈开发者
> 核心价值：隐私第一 + 大文件性能 + 可折叠树形视图

---

## REQ-001: 单文件离线部署
**用户故事**: 作为开发者，我想要下载一个 HTML 文件就能使用，以便在无网络/内网环境下工作
**验收标准**:
- WHEN 用户打开 index.html THEN 系统 SHALL 在纯浏览器环境下加载全部功能
- WHEN 用户断开网络 THEN 系统 SHALL 正常运行，不出现加载失败
- WHILE 用户使用时 系统 SHALL 不发起任何 HTTP/HTTPS 请求

## REQ-002: JSON 输入方式
**用户故事**: 作为开发者，我想要多种方式输入 JSON，以便快速加载数据
**验收标准**:
- WHEN 用户拖拽 .json 文件到页面 THEN 系统 SHALL 读取文件内容并解析（不上传到服务器）
- WHEN 用户粘贴 JSON 文本到输入框 THEN 系统 SHALL 实时解析并渲染树
- WHEN 用户点击"打开文件"按钮 THEN 系统 SHALL 使用 FileReader API 读取本地文件
- WHEN 文件超过 10MB THEN 系统 SHALL 显示加载进度并使用 Web Worker 解析

## REQ-003: 树形渲染
**用户故事**: 作为开发者，我想要以可折叠的树形结构浏览 JSON，以便快速理解嵌套结构
**验收标准**:
- WHEN JSON 解析成功 THEN 系统 SHALL 以树形结构渲染，显示 key 和 value
- WHEN 用户点击节点 THEN 系统 SHALL 折叠/展开该节点的子节点
- WHEN 节点是对象 THEN 系统 SHALL 显示 `{...}` 图标和属性数量
- WHEN 节点是数组 THEN 系统 SHALL 显示 `[...]` 图标和元素数量
- WHEN 节点是字符串 THEN 系统 SHALL 显示绿色高亮和引号
- WHEN 节点是数字 THEN 系统 SHALL 显示蓝色高亮
- WHEN 节点是布尔/null THEN 系统 SHALL 显示橙色高亮

## REQ-004: 搜索功能
**用户故事**: 作为开发者，我想要搜索 JSON 中的 key 或 value，以便快速定位数据
**验收标准**:
- WHEN 用户在搜索框输入关键词 THEN 系统 SHALL 高亮所有匹配的 key 和 value
- WHEN 用户按 Enter THEN 系统 SHALL 跳转到下一个匹配项
- WHEN 用户按 Shift+Enter THEN 系统 SHALL 跳转到上一个匹配项
- WHEN 搜索框为空 THEN 系统 SHALL 清除所有高亮
- WHILE 搜索时 系统 SHALL 显示匹配总数和当前索引（如 "3/15"）

## REQ-005: 路径复制
**用户故事**: 作为开发者，我想要复制 JSON 节点的路径，以便在代码中引用
**验收标准**:
- WHEN 用户右键点击节点 THEN 系统 SHALL 显示上下文菜单
- WHEN 用户选择"复制路径" THEN 系统 SHALL 将路径写入剪贴板（如 `data.users[0].name`）
- WHEN 用户悬停节点 THEN 系统 SHALL 在底部状态栏显示完整路径

## REQ-006: 统计面板
**用户故事**: 作为开发者，我想要查看 JSON 的统计信息，以便了解数据结构
**验收标准**:
- WHEN JSON 加载完成 THEN 系统 SHALL 显示：总 key 数、总字符数、最大深度、类型分布
- WHEN 用户点击"统计"按钮 THEN 系统 SHALL 展开/收起统计面板
- WHILE 统计面板展开时 系统 SHALL 实时更新数据

## REQ-007: 格式化/压缩
**用户故事**: 作为开发者，我想要格式化或压缩 JSON，以便复制使用
**验收标准**:
- WHEN 用户点击"格式化" THEN 系统 SHALL 输出缩进 2 空格的 JSON
- WHEN 用户点击"压缩" THEN 系统 SHALL 输出单行 JSON
- WHEN 用户点击"复制" THEN 系统 SHALL 将格式化结果写入剪贴板

## REQ-008: 大文件性能
**用户故事**: 作为开发者，我想要流畅浏览 10MB+ 的 JSON 文件
**验收标准**:
- WHEN 文件 < 1MB THEN 系统 SHALL 在 500ms 内完成渲染
- WHEN 文件 1-10MB THEN 系统 SHALL 在 3 秒内完成渲染
- WHEN 文件 > 10MB THEN 系统 SHALL 使用虚拟滚动，只渲染可见节点
- WHILE 滚动时 系统 SHALL 保持 60fps 流畅度

## REQ-009: 暗色主题 + 响应式
**用户故事**: 作为开发者，我想要暗色主题和移动端支持
**验收标准**:
- WHEN 用户打开页面 THEN 系统 SHALL 显示暗色主题
- WHEN 窗口宽度 ≤ 768px THEN 系统 SHALL 自适应布局
- WHILE 使用时 系统 SHALL 使用 CSS 变量驱动主题

## REQ-010: 状态栏 + 键盘快捷键
**用户故事**: 作为开发者，我想要快捷键操作和状态信息
**验收标准**:
- WHEN 用户悬停节点 THEN 系统 SHALL 在状态栏显示：路径、类型、字符数
- WHEN 用户按 Ctrl+F THEN 系统 SHALL 聚焦搜索框
- WHEN 用户按 Escape THEN 系统 SHALL 清除搜索
- WHEN 用户按 Ctrl+O THEN 系统 SHALL 打开文件选择器
