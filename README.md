# ssai.im 演示与临时项目托管

本仓库通过 GitHub Pages 自动部署到 `https://ssai.im`（HTTPS）。

## 如何上线新的演示/临时项目

1. 将静态页面或前端打包产物放入 `demos/<项目名>/`（例如 `demos/ai-demo/index.html`）。
2. 提交并推送到 `main` 分支，约 30 秒后自动生效：
   - 访问地址：`https://ssai.im/demos/<项目名>/`
3. 也可以让「杂活小运维」帮你直接打包推送，或为独立仓库绑定子域名（如 `demo1.ssai.im`）。
