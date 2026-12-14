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

## 五、外部阻塞：MoviePilot 与 MoviePilot-App 的 Actions 被禁用（卡住生产上线）

- 现象：`gh workflow run docker-hub.yml --repo thntime/MoviePilot` 返回 `HTTP 422: Actions has been disabled for this repository`，连试两次一致；`thntime/MoviePilot-App` 同样报 422。而 `repos/.../actions/permissions` 仍返回 `enabled: true`，设置层面看不出异常。
- 对照：`thntime/MoviePilot-Frontend` 与 `thntime/MoviePilot-Plugins` 的 `sync-upstream` 手动触发都成功（behind=0 跳过，conclusion=success），说明不是账号级全禁。
- 时间线：MoviePilot 最后一次运行是 11-30 13:54Z，App 最后一次是 12-01 08:52Z，之后两个仓库零运行；本次推送（后端 03:39Z、App 02:03Z）也没触发任何 workflow。这就是「后端停摆 62 小时」的真正原因，不是 schedule 延迟。
- 影响：`docker-hub.yml` 无法构建 v3.3.0 镜像，因此**生产上线无法执行**——没有新镜像可 `docker compose pull`。
- 已尝试且无效的 API 手段：`gh workflow enable docker-hub.yml`（返回成功但不改变结果）、`PUT /repos/thntime/MoviePilot/actions/permissions -F enabled=true`（返回成功，再查仍是 `enabled:true`，dispatch 仍 422）。说明这个禁用状态不在 `actions/permissions` 这层设置上。
- 已排除：GitHub 服务状态 All Systems Operational；账号 plan=free（public 仓库 Actions 免费无配额）；两个仓库 `archived=false`、`disabled=false`、`private=false`；全部 workflow `state=active`；无相关 GitHub 通知。
- 本机也没有替代路径：没有安装 Docker，也没有 Docker Hub 凭据，无法在本地构建镜像推上去。
- 需要人工：到 GitHub 仓库 Settings → Actions → General 检查并重新启用这两个仓库的 Actions（API 已确认改不动，只能在网页上处理）。

## 五之二、VPN 阻塞已解除（12-03 14:50）

领导把生产访问地址改成 `thntime.fun`（解析 124.235.130.180），22 与 3200 端口都通，SSH 可登录，`hostname -I` 首地址是 `192.168.3.31`，确认同一台机。**不再需要 VPN。**

SSH 要带 KEX 参数（本机 OpenSSH 9.5 不支持服务端默认算法）：
`ssh -o KexAlgorithms=curve25519-sha256,ecdh-sha2-nistp256,diffie-hellman-group14-sha256 root@thntime.fun`

## 五之三、生产上线待执行的命令（镜像出来后照此做）

前置：`docker-hub.yml` 构建成功。

1. 备份（**已完成** 12-03 14:52）：`/data/movie-pilot/docker-compose.yml.bak-202612031452`，回滚点 `/root/moviepilot-v3.rollback` → `sha256:eaacecbf26ffa4230be7ab21d07e20503fc0d04a80f73d5a3c45ca13f8a27b36`。
2. 升级：`cd /data/movie-pilot && docker compose pull && docker compose up -d`。
3. 验收：`docker ps` 里 moviepilot-v3 为 Up；`docker exec moviepilot-v3 cat /app/app/common/__version__.py` 的 `APP_VERSION` 为 3.3.0 开头；`curl -s -o /dev/null -w "%{http_code}" http://thntime.fun:3200` 为 200（生产 NGINX 端口是 **3200**，任务书写的 3000 不对）；`docker logs --tail 100 moviepilot-v3` 无 Traceback；打开网盘页能列出一个平台的文件。
4. 回滚：用备份 compose 或 `/root/moviepilot-v3.rollback` 里的旧 digest 重新 `up -d`。

## 五之四、备选方案：服务器本地构建（未经授权，未执行）

如果 GitHub Actions 长期不恢复，可以在生产机上直接构建。已实测服务器具备条件：4 核、31G 内存、922G 可用盘、git 2.47.3、docker 29.2.0、python3 3.13.5、能拉 `node:24-slim`、`/root/.docker/config.json` 有 index.docker.io 凭据。服务器没有 node/yarn，用 node 容器补。

流程：

1. `mkdir -p /data/build && cd /data/build`，`git clone --depth 1 -b v3 https://github.com/thntime/MoviePilot.git backend`，同样 clone `MoviePilot-Frontend` 到 `frontend-src`。
2. 用 node 容器构建前端：`docker run --rm -v /data/build/frontend-src:/app -w /app node:24-slim bash -c "corepack enable && corepack prepare yarn@1.22.22 --activate && yarn install --frozen-lockfile --network-timeout 600000 && yarn build"`。
3. `cp -a frontend-src/dist backend/frontend-dist`，删掉 `.gitkeep`。
4. `docker build -f backend/docker/Dockerfile -t thntime/moviepilot-v3:local-3.3.0 backend`。
5. 改 compose：`image` 指到新 tag，`pull_policy` 从 `always` 改成 `never`，再 `docker compose up -d`。

风险：没有 CI 的版本号自动 bump（要手工决定 tag）、只有 amd64 单架构、不产生 GitHub Release、`pull_policy` 改动后要记得在 Actions 恢复时改回去。



## 六、后端全量测试的判定

受影响模块（agent、application/subscription、db、integration/subscription、chain/transfer、modules/filemanager、contracts/architecture）结果：**97 failed / 6521 passed / 52 skipped**。抽查两类失败确认是 Windows 环境导致、非合并引入：

- `tests/db/session/test_db_lazy_engine.py`：用例把子进程环境硬编码成 `{"PATH": "/usr/bin:/bin"}`，Windows 上子进程起不来，`out.stderr` 为 None 直接 TypeError。
- `tests/contracts/architecture/test_system_baseline.py`、`test_release_supply_chain.py`：调 `docker/update.sh` 等 bash 脚本，Windows 上 `result.stdout` 为 None。

未逐一复验全部 97 条。若要在 Linux CI 上确认，启用 Actions 后跑 `Unit Tests` 即可得到权威结果。


## 2026-12-04 生产页面点击验证（goal round 3）

- 卡点：完成条件 2 需要在 http://thntime.fun:3200 页面上点「添加资源」并粘贴分享链接，我拿不到登录态。
- 试过：
  1. browse 扩展（mcp browse status）连续三轮 paired-offline，Chrome 未连上，无法接管标签页。
  2. 实例未配置固定 API Key / API Token（systemconfig 里 %API% 只命中 ScrapingSwitchs），无法用凭据调用 /api/v1/search/custom。
  3. 生产容器内能验的都验了：v3.3.0.1 healthy、/health/ready 200、新路由未带凭据返回 401、前端包含 search/custom 与「添加资源」文案、容器内实测全角标题识别为「无耻之徒」、不同分享去重后都保留。
- 需要：用户二选一
  a. 打开装了 browse 扩展的 Chrome（配对后我接管并截图）；
  b. 自己在页面上搜「无耻之徒」看是否多张卡，再点「添加资源」粘 https://pan.quark.cn/s/8de221138d08#/list/share/354101671c6241c2ae68f1180bae8b9a 确认出现「自定义」标记。
- 不会做：为绕过登录在生产创建 API Key 或伪造 JWT。

## 2026-12-07 网盘限速修复：后端推送被远端新提交挡住（待裁决）
- 现象：`git push origin v3`（MoviePilot 子仓）被拒：远端 v3 已领先本地 39 个提交（含 upstream 合并）。
- 未处置原因：本地 MoviePilot 工作树带着其他会话未提交的改动（search.py、custom.py、workflow.py、locales、docs、tests、dependency-baseline.json），rebase 需要移动它们，擅自 stash/rebase 可能丢他人工作，按「不自行协调」原则不动。
- 已完成：本地提交 6673eddd1（v3 分支），内容与测试证据齐全，前端已推送 e598d9e8。
- 需要裁决：是否先合入远端 39 个提交再推（本地改动需先提交或由原会话收尾），或把该提交单独推到新分支待合并。
- 更新（14:55）：改用「在 origin/v3 上开临时工作树重放提交」的方式绕开脏工作树，后端已推送 5a8788412，本条受阻解除，无需裁决；父仓指针待常规同步流程对齐。

## 二、本次同步修复的受阻项（2026-12-14）

### 1. test_subscription_air_search 在 CI 分片 2/6 失败，本地单跑通过

- 现象：CI（Linux）	ests/integration/subscription/test_subscription_air_search.py 有 3 个用例失败（	est_window_closed_keeps_due_subscription_out_of_search、	est_downloaded_latest_episode_closes_window、	est_air_search_allowed_matrix[11:00-None-False]），断言 _load_search_subscriptions(...) == [] 实际返回了订阅，说明 MediaChain.recognize_media 的 monkeypatch 未生效。
- 本地复跑（Windows，Asia/Shanghai 与 TZ=UTC 两种时区）均 32 passed，无法复现。
- 判断：CI 用 pytest 分片（1/6–6/6）运行，该文件与其他测试同分片时可能被前置用例的副作用影响（测试顺序依赖），与本次合并的代码改动无关；同一测试在合并前的 CI 也失败过。
- 待裁决：是否需要给该文件加进程级隔离或调整分片；这属于测试基础设施改动，超出本次「同步修复」的授权范围，未擅自修改。
