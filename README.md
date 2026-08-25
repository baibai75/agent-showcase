# 视频号文案拆解 & 二创 Agent · 公开展示页

把「视频号图书带货脚本拆解与二创 Agent」以安全、静态的方式公开展示：
功能、工作流、输出规范、能力边界，并内置一个前端模拟的"处理演示"。

## 安全设计

- 纯静态单文件 HTML：无后端、无表单、无 API 调用
- 不含任何真实业务数据、凭据（app_id / token）、真实视频内容
- 演示数据全部标注"示例"，非真实业务输出
- Agent 仅在授权环境内运行，不对公众提供服务

## 本地预览

直接双击 `index.html`，或用本地服务：

```bash
cd agent-showcase
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 部署到 GitHub Pages（步骤见 DEPLOY.md）

推荐：GitHub Pages 免费、HTTPS、永久公网链接。
