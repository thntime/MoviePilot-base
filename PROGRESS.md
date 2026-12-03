# PROGRESS

- 目标：后端/前端/App/Plugins 四仓跟上上游，修好定时同步，本地父仓对齐，生产上线 v3.3.0。
- 顺序：后端 → 前端 → App → Plugins 与定时 → 本地对齐 → 生产。
- 最大风险：后端 25 个上游提交 × 299 个自有提交，`subscription/activity.py` 与 locales 冲突可能吃掉订阅回收逻辑；v3.3.0 跨中版本，生产回滚只能靠镜像 digest。
- 任务 0 核对结果：behind 25/10/47/6 与文档一致；本地头 7a06eae5/916c569c/45b275d1/14db9690 一致。
- 生产：SSH 已通（本机 OpenSSH 9.5 不支持服务端默认 KEX，命令需带 `-o KexAlgorithms=curve25519-sha256,ecdh-sha2-nistp256,diffie-hellman-group14-sha256`）；compose 在 `/data/movie-pilot/docker-compose.yml`；端口是 NGINX 3200 / 后端 3201，**不是文档写的 3000**，验收按 3200；当前版本 v3.2.17.1。
- 测试命令确认为 `uv run pytest tests/ -q`（pytest 9.0.3，uv 已装）。
- 已完成：后端 merge `aeb34b088`、前端 merge `5d1e9dd4`、App merge `bc0fb6a` + 工作流治本 `e421d79`、Plugins merge 已推送 `9743792a`（behind=0）。
- 环境差异：本机 uv 0.11.21 低于 pyproject 要求的 0.12.5，改用 `MoviePilot/.venv/Scripts/python.exe` 直接跑；Windows 下 `open()` 默认 GBK 会让测试收集报 UnicodeDecodeError，需 `PYTHONUTF8=1`；本机 bash 是 WSL 且无 python3，`scripts/sync-app-version.sh` 的 python 调用改用 `PYTHON` 环境变量回退。
- 下一步：等后端全量测试与前端全量单测结果，修失败后推送后端/前端。
