# 阿妥官方插件源（Atuo Official Plugin Registry）

本仓库是阿妥官方可下载插件索引与签名插件包仓库。索引文件为 registry.json（schemaVersion=1），所有插件包均附带 Ed25519 签名与逐文件 SHA-256 哈希。

## 当前官方插件（统一 PluginV1 声明式工作流引擎）

随 App 内置（预装但同一引擎、同一权限与 ToolGateway 体系）：
- atuo.official.qrcode（二维码工具：生成、相册识别、自检）
- atuo.official.ai-monitor（AI 运行监控：用量与轨迹查询入口）

官方索引中可下载安装（不在宿主 App 预置其工具或工作流代码）：
1. atuo.deep-research（深度研究）：多轮网页搜索、正文实读、真实来源引用与 Markdown 报告导出。
2. atuo.knowledge-base（个人知识库）：笔记、网页、文本文件与聊天摘录的隔离持久化检索，带来源。
3. atuo.web-monitor（网页更新监控）：复用阿妥 TaskExecutionController 与 WorkScheduler 后台调度检测正文变化。
4. atuo.mcp-connector（MCP 连接器）：远程 HTTPS MCP initialize / tools/list / tools/call，动态注册远程工具。
5. atuo.github-connector（GitHub 连接器）：仓库搜索、文件读取、Issues、Release、创建 Issue（写操作需当次确认与 Token）。

## 包格式与安全

- 每个包以 .atplugin 标准 ZIP 打包（deflate），包含 manifest.json、tools/<toolId>.json、resources/usage.txt。
- manifest.files 记录每个非 manifest 文件的 SHA-256；manifest.signature 为 Ed25519 签名（alg=ed25519，签名覆盖规范化的 manifest（不含 signature/files）与全部文件 SHA-256 映射）。
- 仓库中 package.atplugin.b64 是 .atplugin 字节的 Base64 文本载体（避免文本 Git 接口损坏二进制字节）。App 下载后自动解回原始 .atplugin 字节，先核对 registry.json 固定的 SHA-256 与字节大小，再逐文件核对 SHA-256 与 Ed25519 签名；内置官方公钥不信任即拒绝。
- registry.json 内 downloadUrl 全部固定到不可变 commit SHA，绝不静默跟随 main/latest 改变内容。
