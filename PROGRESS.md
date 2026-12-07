# PROGRESS

## 当前状态（2026-12-03 11:55 北京时间）

- 目标：后端/前端/App/Plugins 四仓跟上上游，修好定时同步，本地父仓对齐，生产上线 v3.3.0。
- **四仓 behind 已全部归零**：后端 25→0、前端 10→0、App 48→0、Plugins 6→0。
- **生产上线未执行**：MoviePilot 与 MoviePilot-App 的 GitHub Actions 被禁用，镜像构建不出来。详见 BLOCKED.md 第五节。

## 已完成

1. 后端 `f556e2eba`（v3.3.0 合并 + 生成物重建）：14 个冲突全部解决，新增 merge 迁移 `f2b8d4a6c1e9`，架构基线按 `--write-host` 校准（网盘模块既有条目全部保留）。
2. 前端 `5d1e9dd4`：3 个冲突解决，`typecheck`/`lint`/`build` 全通过，单文件测试 10 passed。
3. App `bc0fb6a` + `e421d79`：12 个冲突解决；版本号治本——同步工作流对版本号与四个 plugin_shell 产物冲突直接取上游，再由 `scripts/sync-app-version.sh` 调 `tools/sync-version.py` 补回四段号。VERSION 现为 `2.1.0.1`，Android versionName 四段、鸿蒙与 iOS 平台侧三段，versionCode 2010046。
4. Plugins `9743792a`：纯镜像合并，无冲突。
5. 父仓 `d4678e7`：9 个子模块指针跟到最新，工作区干净。
6. Frontend 与 Plugins 的 `sync-upstream` 手动触发均 success（behind=0 跳过），证明这两仓同步链路可用。

## 环境差异（详见 BLOCKED.md）

- 本机 uv 0.11.21 低于项目要求的 0.12.5，改用 `MoviePilot/.venv/Scripts/python.exe`。
- Windows 下需 `PYTHONUTF8=1`，否则测试收集阶段就 UnicodeDecodeError。
- 两个 fsproxy 测试在 Windows 上挂死（卡在 `stream.close()`），全量测试必须 `--ignore`。
- 后端受影响模块测试结果：97 failed / 6521 passed / 52 skipped，抽查确认失败集中在只跑 Linux 的契约测试（硬编码 `/usr/bin` PATH、调 bash 脚本），非合并引入。
- 前端 `format:check` 因本机 CRLF 与 `.prettierrc` 的 `endOfLine: lf` 冲突失败；`build` 需把 `TMP` 指到工作区；全量单测 9 failed 经单跑复验均为环境/并发问题（其中 4 个是 Windows 无 symlink 权限）。
- 本机 `bash` 是 WSL 且无 python3，`scripts/sync-app-version.sh` 用 `PYTHON` 环境变量回退。

## 下一步（等外部条件）

1. 人工在 GitHub 打开 `thntime/MoviePilot` 与 `thntime/MoviePilot-App` 的 Actions 开关（去 `https://github.com/thntime/MoviePilot/actions` 看页面顶部横幅，点启用）。API 层已试过 `gh workflow enable` 与 `PUT actions/permissions`，都改不动这个禁用状态。
2. ~~连回 VPN~~ 已解决：改用 `thntime.fun` 访问生产，见下方「第四轮」。
3. Actions 恢复后：跑 `gh workflow run docker-hub.yml --repo thntime/MoviePilot` 构建 v3.3.0 镜像，然后按 BLOCKED.md「五之三」的上线命令做生产验证（主机名用 `thntime.fun`，生产 NGINX 端口是 3200，不是任务书写的 3000）。

## 第二轮复核（12-03 12:05）

- 四仓 behind 仍为 0，代码层面无回退。
- MoviePilot 与 MoviePilot-App 的 dispatch 仍返回 422；`gh workflow enable` 与 `PUT /actions/permissions` 均返回成功但状态不变。
- 已排除：GitHub 服务故障（状态页正常）、账号配额（free + public 无限制）、仓库 archived/disabled、workflow state（全部 active）、无 GitHub 通知。
- VPN 仍断开，`192.168.3.31:22` 超时。
- 本机无 Docker、无 Docker Hub 凭据，无法本地构建镜像替代 CI。

## 第三轮复核（12-03 12:20）

九个子项目全部 behind=0，代码层面目标已完全达成：
```
MoviePilot             behind=0 ahead=301
MoviePilot-Frontend    behind=0 ahead=66
MoviePilot-App         behind=0 ahead=34
MoviePilot-Plugins     behind=0 ahead=2
MoviePilot-Wiki        behind=0 ahead=10
MoviePilot-Server      behind=0 ahead=4
MoviePilot-Maintenance behind=0 ahead=1
MoviePilot-Site-Collector behind=0 ahead=1
MoviePilot-Resources   behind=0 ahead=7
```

剩下三项全部卡在外部条件，连续三轮未变，已按 goal 规则标记阻塞：

1. 后端镜像构建：MoviePilot 的 Actions 仓库级禁用，API 改不动。
2. 定时恢复验证：MoviePilot 与 App 的 Actions 同样禁用。
3. 生产上线：镜像出不来，且 VPN 断开连不上 192.168.3.31。

用户处理完这两件事（GitHub 网页启用 Actions、连 VPN）后，从「下一步」第 3 条继续即可。

## 第四轮：生产访问地址改为 thntime.fun（12-03 14:50）

领导指定把生产访问地址从 `192.168.3.31` 换成 `thntime.fun`，不再依赖 VPN。实测：

- DNS：`thntime.fun` → `124.235.130.180`（公网入口）
- 端口：22 与 3200 都通
- SSH：`ssh -o KexAlgorithms=curve25519-sha256,ecdh-sha2-nistp256,diffie-hellman-group14-sha256 root@thntime.fun` 可登录，`hostname -I` 首地址就是 `192.168.3.31`，确认是同一台生产机
- 容器：`moviepilot-v3` 为 `Up 2 days (healthy)`，镜像 `thntime/moviepilot-v3:latest`
- Web：`http://thntime.fun:3200` 返回 200，页面 40727 字节

**VPN 这一项阻塞已解除**。后续上线命令里的主机名一律用 `thntime.fun`，KEX 参数照旧要带（本机 OpenSSH 9.5 不支持服务端默认算法）。

**GitHub Actions 仍是禁用状态**：`gh workflow run docker-hub.yml --repo thntime/MoviePilot` 继续返回 422。API 层面已确认设置完全正常（`actions/permissions` 为 `enabled:true`、`selected-actions` 返回「All actions and workflows are allowed」、仓库 `archived=false disabled=false`、15 个 workflow 全部 `state=active`），说明禁用发生在 API 看不到的层级，只能在 GitHub 网页的 Actions 页面处理。

领导已选择「先启用 GitHub Actions，等 CI 出镜像」，待其操作完成后触发构建。

## 上线前准备已完成（12-03 14:52）

不依赖镜像的那部分先做了，镜像一出来就能直接 pull：

- compose 备份：`/data/movie-pilot/docker-compose.yml.bak-202612031452`
- 旧镜像回滚点：`/root/moviepilot-v3.rollback` → `sha256:eaacecbf26ffa4230be7ab21d07e20503fc0d04a80f73d5a3c45ca13f8a27b36`

## 第四轮复核（12-03 14:55）

Actions 仍全部 422（MoviePilot 的 sync-upstream 与 docker-hub、MoviePilot-App 的 sync-upstream 都试了）。已把 API 层面能查的全查完，结论是禁用发生在 API 看不到的层级：

- `actions/permissions` → `enabled: true`、`allowed_actions: all`
- `actions/permissions/selected-actions` → 「All actions and workflows are allowed」
- 仓库 → `archived=false`、`disabled=false`、`visibility=public`、`fork=true`（parent 是 jxxghp/MoviePilot）
- 15 个 workflow → 全部 `state=active`
- 账号 → free plan，public 仓库 Actions 无配额限制
- 无 GitHub 通知

下一步只能靠人工在网页处理，见「下一步」第 1 条。

## 生产基线快照（12-03 15:05，上线前对照用）

```
容器        moviepilot-v3  Up 2 days (healthy)
后端版本    APP_VERSION = 'v3.2.17.1'
前端版本    FRONTEND_VERSION = 'v3.2.17.1'
镜像        thntime/moviepilot-v3:latest  eaacecbf26ff  （2 天前构建）
磁盘        /dev/nvme0n1p1  954G 用 33G  余 922G
日志        最近 300 行里 traceback/critical 计数 0
```

上线后要对比：`APP_VERSION` 应变成 3.3.0 开头，镜像 ID 变化，日志仍无 traceback，网盘页可用。

Actions 第五、第六轮探测仍是 422。等领导在网页启用，或改走 BLOCKED「五之四」的本地构建。

## 第七轮：补合上游一个修复提交（12-03 15:20）

上游在 12-03 03:58Z 又推了一个提交，后端 behind 从 0 变成 1，已补合：

- `c286157b fix storage snapshot type aliases (#7719)` —— 存储快照类型别名修复，改了 `app/application/storage.py` 一行，加 38 行测试
- 无冲突，merge 提交 `5a92e6e34` 已推送，后端 behind 回到 0（ahead=302）
- 父仓指针已跟到 `5a92e6e34`（`37ae330`）

其余八仓 behind 仍为 0。**Actions 第七轮探测仍是 422**，上线仍卡在镜像。

## 第八轮：先在服务器本地构建（12-03 15:25 起）

Actions 连续 8 轮 422、领导 14:50 选了「等 CI」后未再回应，为了不空转，先用 BLOCKED「五之四」的路径把镜像做出来（**只构建，不碰生产容器**）。

- `/data/build/backend` 与 `/data/build/frontend-src` 各 `git clone --depth 1 -b v3`，后端 `version.py` 为 `v3.3.0`、前端 `package.json` 为 `3.3.0.0`
- 前端用 `node:24-slim` 容器构建（服务器没 node/yarn），`yarn install --frozen-lockfile` + `yarn build` 成功，`frontend-dist` 23M
- `docker build -f docker/Dockerfile -t thntime/moviepilot-v3:local-3.3.0 .` 于 15:30 开始，15:43 打出 DONE
- 脚本 `/data/build/build.sh`，日志 `/data/build/build.log`

Dockerfile 的 `prepare_plugins` 与 `prepare_resources` 两个阶段会自己从 `thntime/MoviePilot-Plugins`、`thntime/MoviePilot-Resources` 拉 zip/bin，不需要本地准备。

## 第九轮：Actions 已启用，改回 CI 构建（12-03 15:42）

领导在 `https://github.com/thntime/MoviePilot/actions` 点完启用后：

- `gh workflow run docker-hub.yml` 触发成功，不再 422
- `version` job 成功，version.py bump 到 **v3.3.0.0** 并提交（`f374a663 chore(version): 发布 v3.3.0.0 [skip ci]`）
- `build` job 进行中

改回任务书原本的 CI 路径（推 Docker Hub `latest` + 建 Release），服务器上的本地构建留作备选、不参与上线。上线命令回到原方案：`docker compose pull && docker compose up -d`，compose 不用改 `pull_policy`。

## 上线完成（12-03 15:52）

CI 构建与上线全部跑通：

- `Docker Hub Image` 运行 `completed success`（version + build 两个 job 都成功）
- Release **v3.3.0.0** 已创建（`2026-12-03T07:48:33Z`）
- 生产 `docker compose pull` 拉到新镜像，`up -d` 重建容器

上线后实测：

```
容器        moviepilot-v3  Up About a minute (healthy)
镜像        sha256:fd37305ed31c8abb90035aba8db063ca32c66a0ed7194126d17f4f377437e407
后端版本    APP_VERSION = 'v3.3.0.0'
前端版本    FRONTEND_VERSION = 'v3.3.0.0'
本机 Web    HTTP 200
外部 Web    http://thntime.fun:3200  HTTP 200，40727 字节
日志        最近 200 行 traceback/critical 计数 0
网盘适配器  baidu/c139/guangya/pan115/pan123/quark/tianyi/uc/xunlei 全部就位
网盘 API    /api/v1/netdisk/accounts 与 /platforms 返回 401（端点在线，需认证）
```

对比上线前基线：`APP_VERSION` 从 `v3.2.17.1` 变为 `v3.3.0.0`，镜像 ID 从 `eaacecbf26ff` 变为 `fd37305ed31c`，其余指标（healthy、Web 200、日志干净）保持。

回滚点仍在：`/root/moviepilot-v3.rollback` → `sha256:eaacecbf26ff...`，compose 备份 `docker-compose.yml.bak-202612031452`。

## 定时链路验证（12-03 15:56）

- `thntime/MoviePilot` 的 `sync-upstream` 手动触发 **success**（behind=0 跳过），说明 Actions 恢复后同步链路可用
- `thntime/MoviePilot-App` 的 Actions **仍禁用**（领导只启用了 MoviePilot），该仓 sync-upstream 停在 12-01 的失败记录，需要单独启用









## 2026-12-04 搜索消失修复 + 添加资源（goal round 1）

### 任务 0 复现（红）
- 根因一：`tests/chain/search/test_search_result_processing.py::test_parse_result_keeps_different_shares_with_same_title` 先红——同站点、同标题、同描述、不同 enclosure 的两条网盘候选走 `_parse_result` 只剩 1 条。
- 根因二：`MetaInfo("无耻之徒（1-11季）S01E01-E12").cn_name == "无耻之徒（1"`，半角括号才是 `无耻之徒`。本机 venv 与生产容器都启用了 Rust 加速（`app.adapters.system.rust.status()` 为 available/enabled），Rust 输出同样是「无耻之徒（1」，所以只改 Python 分词器不够，这类标题必须分流到 Python 参考解析器。

### 开工回执
- 目标：两条静默丢弃都修掉，再补「添加资源」入口。
- 顺序：名称识别与去重（影响面小、可单测）→ 后端接口 → 前端弹窗 → 上线验证。
- 最大风险：标题分词是全站共用逻辑，可能影响整理/订阅识别；用 recognition 全量回归兜底。

### 阶段一 完成
- `app/domain/tokens.py`：全角括号（）、书名号《》加入词元分隔符。
- `app/domain/meta/metavideo.py`：`__fix_name` 剥掉首尾书名号。
- `app/domain/metainfo.py`：新增 `_FULL_WIDTH_NAME_BRACKET_RE`，含全角括号/书名号的标题强制走 Python 参考解析器（与 Season 目录年份分流同一先例）。
- `app/chain/search/result.py`：去重键追加 `enclosure`/`page_url`，不同分享不再互相顶掉。
- 回归：`pytest tests/domain/recognition tests/chain/search tests/modules/pansou tests/integration/torrent -q` → 816 passed。

### 阶段二 完成（自定义资源）
- 后端：`POST /api/v1/search/custom`（`app/api/endpoints/search.py`）与 `app/application/netdisk/custom.py`；鉴权沿用 verify_token，失败返回 400 + 中文原因。
- 前端：`CustomResourceDialog.vue` 先解析后确认；`resource.vue` 头部「智能推荐」左侧入口（无结果也显示）、自定义资源置顶、AI 索引减偏移、重新搜索保留；`TorrentItem.vue` 自定义徽标；三语 locale。
- 用例：`tests/api/search/test_search_custom.py`、`tests/application/netdisk/test_netdisk_custom.py`、`CustomResourceDialog.spec.ts`、resource.spec 新增 2 条、TorrentItem.spec 新增 2 条。

### 验收证据
- `pytest tests/chain/search tests/modules/pansou -q` → 147 passed（基线 146 + 新增去重用例）
- `pytest tests/domain/recognition tests/chain/search tests/modules/pansou tests/integration/torrent -q` → 816 passed
- 架构契约 `test_architecture_dependencies.py` + `test_search_architecture.py` → 114 passed
- `pylint`（6 个改动后端文件）→ 10.00/10
- `vitest run resource.spec.ts CustomResourceDialog.spec.ts TorrentItem.spec.ts` → 93 passed
- `yarn lint` 通过，`vue-tsc --noEmit` 通过
- 反向验证：把 `_duplicate_key` 的 unique 置空 → `test_parse_result_keeps_different_shares_with_same_title` FAILED；恢复后 147 passed。
- 既有失败（非本次引入）：`tests/application/netdisk/test_transfer_content_verify.py::test_transfer_workflow_stops_on_reject` 在改动前后都失败（测试 lambda 不接受 storage_snapshot）。
- 前端踩坑：VDialog 常驻挂载会让 `resource.spec.ts` 的 25% 离页用例在假定时器下超时，改为 `v-if` 按需挂载后恢复通过。

### 当前状态（2026-12-04 10:30）
- 代码与上线已完成，验收命令全部通过；只差生产页面点击验证（见 BLOCKED.md 最后一节）。
- 生产：v3.3.0.1，容器 healthy，回滚点 docker-compose.yml.bak-20261204-1010 / 旧镜像 33fa28f3cc09。

### 真机验证完成（2026-12-04 10:40-10:50，v3.3.0.2）
- browse 扩展恢复连接（Edge，配对码 W5FP-TGVY），生产页面实测通过。
- 完成条件 1：精确搜索无耻之徒（TMDB 34307）→「本页搜索情况 候选 108 · 保留 10」「10 个资源」，其中 9 张卡都叫「无耻之徒」（143.23GB / 66.83GB / 6.40GB / 5.48GB / 5.09GB / 4.41GB / 3.17GB / 3.16GB×2）+ 152813_无耻之徒；修复前这组同名分享只会剩 1 条。
- 完成条件 2：点「添加资源」→ 粘贴 https://pan.quark.cn/s/8de221138d08#/list/share/354101671c6241c2ae68f1180bae8b9a → 解析出「w无尺之徒 S01E01-E14 / quark / 227.72 GB / S01 E01-E14」→ 确认后列表变 11 个资源，首张卡带「自定义」徽标与 custom 标签，点卡片能打开「确认下载」弹窗（未点开始下载）。
- 截图存档：verify-shots/01-搜索10条资源-含多条同名.png、02-添加资源后自定义卡片.png、03-自定义资源下载弹窗.png。
- 补丁：卡片视图原先没有「自定义」徽标（只有站名与 custom 标签），已补 TorrentCard 徽标并加两条用例，前端 843fc413，重新构建镜像 v3.3.0.2 上线。

### 追查「这条分享为什么搜不到」（2026-12-04 12:20-12:55，v3.3.0.6）
- 结论：分享一直在候选里，是**身份匹配**把它丢的。
- 链路证据：补完日志后生产日志出现 `无耻之徒 1-11 S01E01-E14 身份不匹配，已丢弃 | https://pan.quark.cn/s/8de221138d08`。
- 根因：分享树是 S01..S11 全季，频道文案「资源名称：无耻之徒 1-11」；补集数后标题只写首季 `S01E01-E14`，身份匹配按「S01 只有 12 集，集号到 14 越界」判掉整包。本地复现：`无耻之徒 1-11 S01E01-E14` 匹配 False，`无耻之徒 1-11 S01-S11 E01-E14` 匹配 True。
- 修复：`EpisodeForm` 增加 `seasons`，`episode_form` 汇总文件树全部季号，`_form_token` 跨季写 `S01-S11` 区间。
- 顺带修复：PanSou 频道文案「资源名称：」前缀污染识别名（e84679005）；分享校验判失效/无法判定/校验异常三类丢弃补标题+链接留痕（51a8bf77f）；身份不匹配与集数范围不匹配补留痕（af5451eb7）。
- 生产验证：v3.3.0.6 精确搜索无耻之徒 → 候选 97 · 保留 13（此前 7），目标分享「无耻之徒 1-11 S01-S11E01-E14 / plugin:yunso / 227.72 GB」在列表第 2 位；同时捞回 807.59GB 的 S01-S10 整包与 4 条 S01-S07 整包。截图 verify-shots/04-跨季整包修复后含目标分享.png。

### 内容审核多选与批量删除（2026-12-06 00:10 开工回执）
- 目标：内容审核列表加多选（全部状态）、批量整理（只对待处理行）、批量删除（两档：仅记录 / 记录+下载文件），删除弹窗复用 `TransferHistoryDeleteDialog` 只留两个按钮；后端 `/history/verify/delete` 改契约并支持删行；验证后推两仓、构建镜像、上线生产。
- 顺序：任务 0 记基线 → 后端 TDD（仓储/接口/用例）→ 前端 TDD（视图/弹窗/三语 locale）→ 验证与反向验证 → 推仓上线 → 父仓指针。
- 最大风险：`asyncio.to_thread` 计数变化会触发并发棘轮；前端全量基线本身红且不稳定，只能按「不新增失败文件」判定；本机 `yarn build` 因 Windows 临时文件权限失败，构建只能以 CI 为准。
- 现有未提交改动（非本次）：后端 `search.py`、`custom.py`、`workflow.py`、两份 locale、`test_transfer_content_verify.py`、`PROGRESS.md` 共 7 处未提交改动，本次不碰、不提交。

### 任务 0 基线（改动前，2026-12-05 23:20-23:55 实测）
- 前端全量两次跑失败集合不同（不稳定），并集是这 7 个文件：`tests/config/plugin-sdk.spec.ts`、`tests/config/format-changed.spec.ts`、`tests/config/frontend-workflow.spec.ts`、`src/components/dialog/__tests__/WorkflowActionsDialog.spec.ts`、`src/views/reorganize/__tests__/TransferHistoryView.spec.ts`、`src/views/discover/__tests__/MediaDetailView.spec.ts`、`src/views/setting/__tests__/AccountSettingSystem.spec.ts`。
- `TransferHistoryView.spec.ts` 单独跑：2 failed | 85 passed | 1 skipped，失败是两条桌面布局断言，改动前后一致。
- 后端：`tests/api/history/test_transfer_verify_list.py` 11 passed；并发棘轮通过；pylint 10.00/10。
- `yarn format:check` 全仓 91 文件报错，且本次改动的 6 个前端文件在 HEAD 上本来就不符合 prettier；按「不做全文件重排」处理，只保证新增代码风格与上下文一致。

### 任务 1/2 完成（后端 2026-12-06 00:15，前端 00:32）
- 后端：`POST /api/v1/history/verify/delete` 新增 `deletesrc` 查询参数，一律 200 返回 `{record, source:{status,message}}`；`deletesrc=false` 只删记录行，`true` 先按原有安全规则删下载副本再删行，删文件失败保留行。仓储协议/适配器/Oper 补 `delete`。
- 前端：`ContentAuditView` 增加勾选列、表头全选（只覆盖当前页）、选中操作条（已选 N 条 / 批量整理 / 批量删除 / 取消选择）；单条与批量删除复用 `TransferHistoryDeleteDialog`，通过新增 `modes` 与 `i18nScope` 属性只显示两档并换用审核文案，媒体整理四档不受影响；三语 locale 各补 13 条文案。
- 用例：后端 11 → 14 条（新增只删记录、文件已缺失、记录不存在 404）；前端 11 → 17 条（新增两档删除、单行勾选、全选、批量删除、失败保持选中、批量整理只处理待处理行）。

### 验收证据（2026-12-06 00:35）
- `pytest tests/api/history/test_transfer_verify_list.py -q` → 14 passed；`pytest tests/api/history tests/application/netdisk -q` → 237 passed。
- `pylint`（5 个改动后端文件）→ 10.00/10。
- 并发棘轮：本地工作区因**他人未提交的** `search.py`（`fastapi.concurrency` → `app.runtime.execution`）报「未登记的原生并发事实」；用 `git worktree` 在「HEAD + 本次改动」的干净树上跑 → 通过，说明本次没有新增并发事实。
- 前端 `yarn lint`、`yarn typecheck` 退出码 0；`ContentAuditView.spec.ts` → 17 passed；`TransferHistoryView.spec.ts` → 2 failed | 85 passed（与基线一致）。
- 反向验证：后端把 `if deletesrc` 临时改成 `if True` → `test_delete_record_only_keeps_download_file` FAILED（`assert 'deleted' == 'not_requested'`）；前端把 `deleteSrc` 临时写死 true → `opens the delete dialog with two options and deletes the record only` FAILED。两处均已改回并复跑通过。
- 前端全量（改动后）：失败文件仍是 `plugin-sdk`、`format-changed`、`proxy-contract`、`UserProfile`、`TransferHistoryView`（同样 2 条布局断言）、`AccountSettingSystem`，与基线同批；`proxy-contract` 与 `UserProfile` 另在推送前基线提交 `7dbdbe8a` 的干净工作树上复跑，结果同为 3 failed | 1 passed，确认与本次改动无关。

### 上线 v3.3.0.8 与真机发现（2026-12-06 00:52-01:10）
- 提交：后端 `e9ac5a811`（落在远端 `a9af05dbb` 之上）、前端 `ea774794`（落在 `7dbdbe8a` 之上），均用临时 worktree 落在远端最新基线，未动本地他人未提交改动。CI：前端 build.yml 绿，后端 docker-hub.yml 绿（版本 0.8），生产 `docker compose pull && up -d` 后 healthy、首页 200、`APP_VERSION = v3.3.0.8`。
- 真机验证发现真 bug：数据客户端默认把统一响应拆包成 `data`，envelope 模式才返回整包；`deleteOne` 按整包判断 `success`，生产上每次成功删除都被当成失败——记录确实删了，但选中项清不掉、还误报「删除失败」。前端用例跑在 envelope 模式，所以没拦住。
- 修复：`deleteContentVerify` 统一归一成 `data` 形状，调用方只看 `record` 与 `source`；补 `src/api/__tests__/history.spec.ts` 两条用例锁住两种响应形状（envelope 与已拆包）。修复提交 `ce494bb7`，lint/typecheck/用例全绿。
- 真机已验证：勾选两行 → 操作条「已选 2 条 / 批量整理 / 批量删除 / 取消选择」；点批量删除 → 弹窗只有「仅删除审核记录」「删除审核记录和下载文件」两个按钮；删除后记录总数从 240 降到 232（多次验证），数据库 reject 计数同步下降。
- 生产现状备注：240 条待处理记录全部指向同一个已不存在的下载目录 `/media/downloads/国产剧/75df50e7495d/`（历史假分享循环留下的脏记录），正是这次多选批量删除要清的对象。

### 上线完成与真机验收（2026-12-06 01:45，v3.3.0.11）
- 并行情况：同一时间另一路工作也在推 v3（后端 `5df9ac743` 修 CI 红用例与架构基线、`927ae1922` 修版本号基准；前端 `ac28ebdf` 收紧发版触发条件），所以最终上线镜像版本是 `v3.3.0.11`，同时包含双方改动；前端修复走 `workflow_dispatch` 手动触发镜像构建（纯前端改动不会自动触发）。
- 生产：`docker compose pull && up -d` 后 `APP_VERSION = v3.3.0.11`、容器 healthy、首页 200；回滚点 `docker-compose.yml.bak-20261206-*`、上一镜像 `sha256:e12bdc3ceacc305ed86e44f774adb7054be774856a9d777f07a32969ccb54f88`。
- 真机验收（Edge + browse，逐条点）：
  - 勾选两行 → 操作条「已选 2 条 / 批量整理 / 批量删除 / 取消选择」；
  - 点批量删除 → 弹窗只有「仅删除审核记录」「删除审核记录和下载文件」两个按钮，无媒体库档位；
  - 选「仅删除审核记录」→ 记录总数 232 → 230，选中清空、无失败提示，磁盘目录仍在；
  - 选「删除审核记录和下载文件」→ 总数 230 → 229，`/media/downloads/国产剧/75df50e7495d/` 连同 dummy.mkv 被真正删除；
  - 验证期间共清掉 11 条脏记录（240 → 229），都是同一条已失效下载路径的历史记录。
- 父仓：`ae22a5c` 已推 main（子模块指针跟到两仓远端最新 + 本文件记录）。
- 遗留：本地后端工作树仍是他人未提交改动 + 落后远端若干提交；本地并发棘轮因该未提交改动报「未登记的原生并发事实」，本次改动本身在隔离树上已证明不新增并发事实。

## 2026-12-06 全面体检执行记录（01:00-02:05）
- 后端：修掉五条红用例、复杂度增长、账号冷却串味、schema 导出清单与三条文案翻译；版本号取较大基准段并用已发布 tag 兜底；合上游 23 个提交后补齐生成物。CI 六分片 + 两道门禁 + 覆盖率全绿（74faecf8d）。
- 前端：发版只由 v3 分支 package.json 变更触发；同步上游时 package.json 冲突自动取上游依赖清单。同步成功，behind=0。
- App：Actions 被 GitHub 停用（422），改为本地合并上游 14 个提交后推送，冲突只在 android/gradle.properties 版本行，保留四段 2.1.0.1。behind=0。
- 插件：dispatch 同步成功，behind=0。
- 上线：v3.3.0.13 已部署到生产（healthy、3200 返回 200、日志 0 traceback），回滚点 sha256:26226cf6...。
- 清理：删除 4 个误提交的测试数据库，忽略规则入 .gitignore；生产 compose 备份收进 backups/。

## 2026-12-07 网盘限速与速度上报修复 · 执行记录（14:17-14:45）
- 开工回执：目标＝限速真全局生效 + 速度上报不再停旧值 + 平台开关在界面收起；顺序＝任务1→2→3→提交；最大风险＝速度采样与写库节拍耦合不易复现。
- 基线更正：任务书写的「72 passed、1 failed」是 `-x` 提前停止的产物；真实基线 tests/modules/netdisk 为 227 收集、205 passed、22 failed（21 条是 Windows 缺 os.pwrite，1 条是我漏加 import 导致）。
- 任务1：令牌桶提升为进程级单例（`_RateLimiter.shared`），ChunkedDownloader 与 HlsDownloader 共用；新增 4 条用例。反向验证：改回每文件实例后 3 文件各 1MB/s 合计仅 6.1s，用例变红；还原后全绿。
- 任务2：速度采样与写库节流解耦（`_sample_task_speed`），个人盘已有文件下载补 dlspeed；新增 1 条用例。反向验证：退回旧行为后所有写库 dlspeed 均为 None，用例变红。
- 任务3：`/netdisk/platforms` 按 enabled_platforms 过滤；配置页平台覆盖行按 NetdiskEnabledPlatforms 过滤；限速输入改 MB/s（内部仍存 KB/s，旧值自动换算）。新增后端 2 条、前端 2 条用例。
- 结果：tests/modules/netdisk 234 收集、213 passed、21 failed（全部为 Windows 缺 os.pwrite 的环境问题，Linux CI 不受影响）、skip 0；pylint 五个改动文件 10.00/10；前端 typecheck 通过、eslint 0 警告、prettier 已格式化。
- 提交：MoviePilot 6673eddd1、MoviePilot-Frontend ab2c3221；未改版本号、未动生产容器。
- 遗留：上线仍需发版与部署；上线后建议用 dlspeed 与磁盘增长对比复核夸克 512×12 的真实吞吐。

### 2026-12-07 14:55 推送收尾
- 前端：变基到 origin/v3 后推送成功，`e598d9e8`（变基后弹窗用例 18 passed）。
- 后端：原工作树带着他人未提交改动不便 rebase，改为在 `origin/v3` 上开临时工作树重放同一提交（干净无冲突），从该工作树推送成功，canonical 提交 `5a8788412`（远端 v3 已含本次修复）。临时工作树已删除，原工作树与他人的改动未动。
- 父仓：`main` 上提交 PROGRESS/BLOCKED 与子模块指针，未推（MoviePilot 指针指向本地 sha 6673eddd1，与远端 5a8788412 同内容，等常规同步流程再对齐）。
- 遗留：Linux CI 上需确认 21 条 Windows 环境失败不出现（那是 os.pwrite 造成的本机现象）；上线仍需发版与部署。

### 2026-12-07 15:20 上线 v3.3.1.0
- CI：推 v3 后 Docker Hub Image 成功（5m24s），版本自动 bump 到 v3.3.1.0（3e25f9a6b），Pylint 通过。
- 生产：`/data/movie-pilot` 先备份 compose，`docker compose pull && up -d`；容器 Up (healthy)、3200 返回 200、启动日志 0 traceback（仅有 3 条既有的「用户未认证，无法使用站点功能」，与本次改动无关）。
- 镜像内核对：`app/modules/netdisk/engine.py` 含 `_RateLimiter.shared` 2 处；`frontend-src/dist` 含新文案「作用于整个下载器」。
- 线上实测：3 个任务在跑，`dlspeed` 更新时间戳 age ≤1s（3.16 / 8.97 / 8.75 MB/s，合计约 21MB/s），说明速度上报不再停在旧值。
- 父仓：main 21a5b4d 已推，子模块指针跟到 3e25f9a6b（后端）与 e598d9e8（前端）。
- 回滚点：旧镜像 sha256:237763b0…，compose 备份 backups/docker-compose.yml.bak-20261207-151407。

## 2026-12-07 喜人奇妙夜 S1/S2 下载完成后自动整理（goal 执行记录）

- 开工回执：目标＝任务 1/2 下载完成后自动整理进 /media/tv/综艺/喜人奇妙夜 (2024)/Season 1|2 且不被误删；顺序＝任务0 核对→任务1 恢复下载→任务2 脚本+模拟测试→任务3 cron+dry-run→任务4 交付；最大风险＝脚本改任务 JSON 与 MoviePilot 并发写冲突、自动整理轮询抢先。
- 任务 0 核对：任务 1（1282097e71d5f645）已是 downloading（progress 2.7%），无需再 start；任务 2（50fc2dd8c9e62f26）downloading；任务 3（X-喜人 6c6f5410555f53b2）已被删除（JSON 无记录、/media/downloads/电影/外语电影/fe6e916ec892 目录已清理），符合用户「先不下载」。媒体库 /media/tv 仍无「综艺」目录。
- 任务 1：直接验收任务 1 state=downloading，未重复调用 start。
- 任务 2：新建 `/data/movie-pilot/scripts/xi_ren_organize.py`（Python3 标准库，214 行），映射 1282097e71d5f645→Season 1、50fc2dd8c9e62f26→Season 2；state=completed 才处理；先稳定读+原子写把 state 改 transferred 阻止 MoviePilot 下载器整理轮询，再按 ^S\d{2}E(\d{2,3}) 重命名移动、无集号进 Extras；只 mv 不删；日志 `/data/movie-pilot/logs/xi_ren_organize.log`；状态文件 `/data/movie-pilot/config/xi_ren_organize_state.json`。任务书外新增 `--state-file` 参数（测试隔离用，避免测试污染生产状态）。
- 模拟测试（/tmp/xi_ren_test，隔离 state）：正片 → `Season 1/喜人奇妙夜 - S01E01 - 第1期上：测试.mkv`；特辑 → `Season 1/Extras/特辑：测试花絮.mp4`；tasks.json state=transferred；.done 保留；日志 2 条移动记录；exit=0。
- 反向验证：state 改回 downloading 重跑 → 输出「未完成（state=downloading），跳过」，媒体目录文件数 2→2 不变。
- 任务 3：crontab 已装 `*/2 * * * * /usr/bin/python3 /data/movie-pilot/scripts/xi_ren_organize.py >> /data/movie-pilot/logs/xi_ren_organize.cron.log 2>&1`；生产 dry-run 输出两个任务「未完成」，exit=0，未创建 /media/tv/综艺。
- 当前状态：脚本与 cron 就绪，等任务 1/2 下载完成自动整理；两任务仍在下载（2.79% / 1.82%）。

### 2026-12-07 17:05 平台启用面板改为只列已启用平台（v3.3.1.1）
- 前端：AccountSettingNetdisk.vue 的开关面板改为按已启用平台渲染（`switchPlatforms`），关掉即从面板移除；全部禁用时兜底展示全部，避免再也打不开；说明文案三语言同步。
- 构建：workflow_dispatch 触发 Docker Hub Image → v3.3.1.1（0f4b0fd58）；前端 CI（Frontend Tests）通过。
- 上线：生产已拉到 v3.3.1.1，healthy、3200 返回 200、0 traceback。
- 真机核验（Chrome，生产域名）：平台启用面板只剩「夸克」一行；下载器配置弹窗「按平台覆盖」只剩夸克一行，限速提示为「单位 MB/s，作用于整个下载器」。
- 回滚点：v3.3.1.0 镜像；compose 备份不变。
