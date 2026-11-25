# Codex 网页创作适配

两个用于网页创作的 Codex 技能适配。MotionSites 适合官网、落地页和视觉迭代，Interactive Garment Starter 适合可交互的服装展示。

[公开服装演示](https://yangwei251003.github.io/codex-web-skill-adapters/skills/interactive-garment-starter/assets/starter/) · [演示与安装入口](https://yangwei251003.github.io/codex-web-skill-adapters/)

![服装示例的实际运行页面](docs/garment-demo.png)

## 安装

从 skills 目录中选择一个或两个技能，将对应目录复制到所用 Codex 的用户技能目录。把模板复制到新的项目位置后再编辑。各目录的 CODEX-INTEGRATION.md 说明依赖和入口。

- MotionSites 添加中英文指令、配方索引修复和 Windows 截图兼容。有关参考提示词与媒体，从上游 [MotionSites](https://github.com/Motionsites-AI/claude-skill) 获取。
- 服装展示保留 [Amir Mušić 上游模板](https://github.com/amirmushichge/interactive-garment-starter) 的可逆转向和触屏浏览。Node 20.6+ 下在 assets/starter 运行 node scripts/serve.mjs，然后打开 http://127.0.0.1:5264/ 。可用 npm test、npm run audit 和 npm run build 核对该模板。

使用本地展示功能无需 API 密钥。可选素材生成工具只有显式提交时会调用外部 API。

原创适配采用 [MIT](LICENSE)，上游代码、服装示例和字体各自保留 MIT 或 OFL 声明。参见各技能目录的许可。
