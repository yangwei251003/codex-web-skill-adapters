# MotionSites 的 Codex 适配

上游 Motionsites-AI/claude-skill 的固定提交 faa30d512e3973e58675c72101a7ef42ed37ae83。指令、脚本和参考按 upstream LICENSE 的 MIT 部分分发。官方示例提示词和媒体由上游提供。

增加 Codex UI 与中文触发，修复代码配方索引，截图脚本支持 Windows Chrome/Edge 发现、穿插参数、失败处理和空图片定位。用 Python 3.10+ 及 Playwright 安装与运行：

    python -m pip install playwright
    python -m playwright install chromium
    python scripts/shoot.py http://127.0.0.1:8000

先启动实际项目的本机服务。调用结果保存在指定截图目录。
