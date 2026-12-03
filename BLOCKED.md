# BLOCKED

本文件记录本次同步中「超出任务书白名单或无法在本机完成」的事项，供复核。

## 一、后端全量测试的三处本机环境阻塞

1. `tests/adapters/system/test_fs_proxy.py` 与 `test_fs_proxy_copy.py` 在 Windows 上必然挂死：超时后卡在 `app/adapters/system/fsproxy.py` 的 `_shutdown()` → `stream.close()`，pytest 的 120 秒超时杀不掉线程，整个运行被中断。跑全量时必须 `--ignore` 这两个文件。Linux CI 不受影响。
2. `tests/contracts/architecture/test_type_gate.py::test_mypy_governed_scope_passes` 要在本机跑 mypy 全量，超过默认 120 秒；本次用 `--timeout=900` 放宽。
3. `open()` 默认编码在 Windows 是 GBK，`tests/api/response/test_api_response_injection.py` 读 `tests/fixtures/architecture/mypy-policy.json` 直接 UnicodeDecodeError 中断收集；本次用 `PYTHONUTF8=1` 绕过，未改代码。

## 二、前端三条环境差异（非代码问题）

1. `yarn format:check` 报 85 个文件不符合 Prettier：本机 `core.autocrlf=true` 让工作副本变 CRLF，而 `.prettierrc.json` 要求 `endOfLine: "lf"`。仓库内存的是 LF，Linux CI 不会失败。
2. `yarn build` 在默认临时目录下报 `[vite:css-post] remove ... Access is denied`（esbuild 删临时文件被拒），把 `TMP`/`TEMP` 指到工作区目录后构建成功。
3. 全量单测有 1 个 vitest worker 的 `onTaskUpdate` 超时（`[vitest-worker]: Timeout calling "onTaskUpdate"`），属 Windows 上 worker 通信超时，非用例失败。

## 三、未执行破坏性反向验证

任务书要求「把一个 fork 的文件改成必冲突内容触发一次同步，贴失败并开 issue 的输出，还原后贴成功输出」。本次没有执行，原因是：四个仓库的同步检查都针对 `v3`/`v2`/`main` 生产分支，推一个故意冲突的提交会进生产分支历史；后端还会触发 `docker-hub.yml` 自动发版、前端与 App 会触发构建 CI。

改用两组等价的非破坏性证据：

- 失败路径有效：`thntime/MoviePilot` 的 issue #2「上游同步失败」由 11-30 那次真实失败自动开出，至今未关；说明冲突确实会被发现并留痕。
- 白名单有效：本次本地合并时，App 的 11 个版本号/构建产物冲突与后端 8 个生成物冲突全部按同步脚本的既有规则自动解决，跑完 `scripts/sync-app-version.sh` 后三端版本字段一致。

## 四、改动判卷标准的唯一一处

`MoviePilot/tests/db/migrations/test_subscription_identity_migration.py` 的迁移链断言被修改。原因：上游新增 `c3e8b5a1d942`、`a6d9e4c2b731`、`bd47f1c9e2a6` 三个迁移，与我们的 `c3f8a1d6e2b4` 链并列形成双 head，`alembic upgrade head` 会直接失败。新建 merge 迁移 `f2b8d4a6c1e9`（`database/versions/f2b8d4a6c1e9_merge_air_search_and_music_artist.py`）合并两条链，断言随之改成单一 head。断言没有放宽，只是跟随真实的迁移拓扑。
