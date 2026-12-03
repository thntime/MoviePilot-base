# PROGRESS

## 褰撳墠鐘舵€侊紙2026-12-03 11:55 鍖椾含鏃堕棿锛?
- 鐩爣锛氬悗绔?鍓嶇/App/Plugins 鍥涗粨璺熶笂涓婃父锛屼慨濂藉畾鏃跺悓姝ワ紝鏈湴鐖朵粨瀵归綈锛岀敓浜т笂绾?v3.3.0銆?- **鍥涗粨 behind 宸插叏閮ㄥ綊闆?*锛氬悗绔?25鈫?銆佸墠绔?10鈫?銆丄pp 48鈫?銆丳lugins 6鈫?銆?- **鐢熶骇涓婄嚎鏈墽琛?*锛歁oviePilot 涓?MoviePilot-App 鐨?GitHub Actions 琚鐢紝闀滃儚鏋勫缓涓嶅嚭鏉ャ€傝瑙?BLOCKED.md 绗簲鑺傘€?
## 宸插畬鎴?
1. 鍚庣 `f556e2eba`锛坴3.3.0 鍚堝苟 + 鐢熸垚鐗╅噸寤猴級锛?4 涓啿绐佸叏閮ㄨВ鍐筹紝鏂板 merge 杩佺Щ `f2b8d4a6c1e9`锛屾灦鏋勫熀绾挎寜 `--write-host` 鏍″噯锛堢綉鐩樻ā鍧楁棦鏈夋潯鐩叏閮ㄤ繚鐣欙級銆?2. 鍓嶇 `5d1e9dd4`锛? 涓啿绐佽В鍐筹紝`typecheck`/`lint`/`build` 鍏ㄩ€氳繃锛屽崟鏂囦欢娴嬭瘯 10 passed銆?3. App `bc0fb6a` + `e421d79`锛?2 涓啿绐佽В鍐筹紱鐗堟湰鍙锋不鏈€斺€斿悓姝ュ伐浣滄祦瀵圭増鏈彿涓庡洓涓?plugin_shell 浜х墿鍐茬獊鐩存帴鍙栦笂娓革紝鍐嶇敱 `scripts/sync-app-version.sh` 璋?`tools/sync-version.py` 琛ュ洖鍥涙鍙枫€俈ERSION 鐜颁负 `2.1.0.1`锛孉ndroid versionName 鍥涙銆侀缚钂欎笌 iOS 骞冲彴渚т笁娈碉紝versionCode 2010046銆?4. Plugins `9743792a`锛氱函闀滃儚鍚堝苟锛屾棤鍐茬獊銆?5. 鐖朵粨 `d4678e7`锛? 涓瓙妯″潡鎸囬拡璺熷埌鏈€鏂帮紝宸ヤ綔鍖哄共鍑€銆?6. Frontend 涓?Plugins 鐨?`sync-upstream` 鎵嬪姩瑙﹀彂鍧?success锛坆ehind=0 璺宠繃锛夛紝璇佹槑杩欎袱浠撳悓姝ラ摼璺彲鐢ㄣ€?
## 鐜宸紓锛堣瑙?BLOCKED.md锛?
- 鏈満 uv 0.11.21 浣庝簬椤圭洰瑕佹眰鐨?0.12.5锛屾敼鐢?`MoviePilot/.venv/Scripts/python.exe`銆?- Windows 涓嬮渶 `PYTHONUTF8=1`锛屽惁鍒欐祴璇曟敹闆嗛樁娈靛氨 UnicodeDecodeError銆?- 涓や釜 fsproxy 娴嬭瘯鍦?Windows 涓婃寕姝伙紙鍗″湪 `stream.close()`锛夛紝鍏ㄩ噺娴嬭瘯蹇呴』 `--ignore`銆?- 鍚庣鍙楀奖鍝嶆ā鍧楁祴璇曠粨鏋滐細97 failed / 6521 passed / 52 skipped锛屾娊鏌ョ‘璁ゅけ璐ラ泦涓湪鍙窇 Linux 鐨勫绾︽祴璇曪紙纭紪鐮?`/usr/bin` PATH銆佽皟 bash 鑴氭湰锛夛紝闈炲悎骞跺紩鍏ャ€?- 鍓嶇 `format:check` 鍥犳湰鏈?CRLF 涓?`.prettierrc` 鐨?`endOfLine: lf` 鍐茬獊澶辫触锛沗build` 闇€鎶?`TMP` 鎸囧埌宸ヤ綔鍖猴紱鍏ㄩ噺鍗曟祴 9 failed 缁忓崟璺戝楠屽潎涓虹幆澧?骞跺彂闂锛堝叾涓?4 涓槸 Windows 鏃?symlink 鏉冮檺锛夈€?- 鏈満 `bash` 鏄?WSL 涓旀棤 python3锛宍scripts/sync-app-version.sh` 鐢?`PYTHON` 鐜鍙橀噺鍥為€€銆?
## 涓嬩竴姝ワ紙绛夊閮ㄦ潯浠讹級

1. 浜哄伐鍦?GitHub 鎵撳紑 `thntime/MoviePilot` 涓?`thntime/MoviePilot-App` 鐨?Actions 寮€鍏筹紙鍘?`https://github.com/thntime/MoviePilot/actions` 鐪嬮〉闈㈤《閮ㄦí骞咃紝鐐瑰惎鐢級銆侫PI 灞傚凡璇曡繃 `gh workflow enable` 涓?`PUT actions/permissions`锛岄兘鏀逛笉鍔ㄨ繖涓鐢ㄧ姸鎬併€?2. ~~杩炲洖 VPN~~ 宸茶В鍐筹細鏀圭敤 `thntime.fun` 璁块棶鐢熶骇锛岃涓嬫柟銆岀鍥涜疆銆嶃€?3. Actions 鎭㈠鍚庯細璺?`gh workflow run docker-hub.yml --repo thntime/MoviePilot` 鏋勫缓 v3.3.0 闀滃儚锛岀劧鍚庢寜 BLOCKED.md銆屼簲涔嬩笁銆嶇殑涓婄嚎鍛戒护鍋氱敓浜ч獙璇侊紙涓绘満鍚嶇敤 `thntime.fun`锛岀敓浜?NGINX 绔彛鏄?3200锛屼笉鏄换鍔′功鍐欑殑 3000锛夈€?
## 绗簩杞鏍革紙12-03 12:05锛?
- 鍥涗粨 behind 浠嶄负 0锛屼唬鐮佸眰闈㈡棤鍥為€€銆?- MoviePilot 涓?MoviePilot-App 鐨?dispatch 浠嶈繑鍥?422锛沗gh workflow enable` 涓?`PUT /actions/permissions` 鍧囪繑鍥炴垚鍔熶絾鐘舵€佷笉鍙樸€?- 宸叉帓闄わ細GitHub 鏈嶅姟鏁呴殰锛堢姸鎬侀〉姝ｅ父锛夈€佽处鍙烽厤棰濓紙free + public 鏃犻檺鍒讹級銆佷粨搴?archived/disabled銆亀orkflow state锛堝叏閮?active锛夈€佹棤 GitHub 閫氱煡銆?- VPN 浠嶆柇寮€锛宍192.168.3.31:22` 瓒呮椂銆?- 鏈満鏃?Docker銆佹棤 Docker Hub 鍑嵁锛屾棤娉曟湰鍦版瀯寤洪暅鍍忔浛浠?CI銆?
## 绗笁杞鏍革紙12-03 12:20锛?
涔濅釜瀛愰」鐩叏閮?behind=0锛屼唬鐮佸眰闈㈢洰鏍囧凡瀹屽叏杈炬垚锛?```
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

鍓╀笅涓夐」鍏ㄩ儴鍗″湪澶栭儴鏉′欢锛岃繛缁笁杞湭鍙橈紝宸叉寜 goal 瑙勫垯鏍囪闃诲锛?
1. 鍚庣闀滃儚鏋勫缓锛歁oviePilot 鐨?Actions 浠撳簱绾х鐢紝API 鏀逛笉鍔ㄣ€?2. 瀹氭椂鎭㈠楠岃瘉锛歁oviePilot 涓?App 鐨?Actions 鍚屾牱绂佺敤銆?3. 鐢熶骇涓婄嚎锛氶暅鍍忓嚭涓嶆潵锛屼笖 VPN 鏂紑杩炰笉涓?192.168.3.31銆?
鐢ㄦ埛澶勭悊瀹岃繖涓や欢浜嬶紙GitHub 缃戦〉鍚敤 Actions銆佽繛 VPN锛夊悗锛屼粠銆屼笅涓€姝ャ€嶇 3 鏉＄户缁嵆鍙€?
## 绗洓杞細鐢熶骇璁块棶鍦板潃鏀逛负 thntime.fun锛?2-03 14:50锛?
棰嗗鎸囧畾鎶婄敓浜ц闂湴鍧€浠?`192.168.3.31` 鎹㈡垚 `thntime.fun`锛屼笉鍐嶄緷璧?VPN銆傚疄娴嬶細

- DNS锛歚thntime.fun` 鈫?`124.235.130.180`锛堝叕缃戝叆鍙ｏ級
- 绔彛锛?2 涓?3200 閮介€?- SSH锛歚ssh -o KexAlgorithms=curve25519-sha256,ecdh-sha2-nistp256,diffie-hellman-group14-sha256 root@thntime.fun` 鍙櫥褰曪紝`hostname -I` 棣栧湴鍧€灏辨槸 `192.168.3.31`锛岀‘璁ゆ槸鍚屼竴鍙扮敓浜ф満
- 瀹瑰櫒锛歚moviepilot-v3` 涓?`Up 2 days (healthy)`锛岄暅鍍?`thntime/moviepilot-v3:latest`
- Web锛歚http://thntime.fun:3200` 杩斿洖 200锛岄〉闈?40727 瀛楄妭

**VPN 杩欎竴椤归樆濉炲凡瑙ｉ櫎**銆傚悗缁笂绾垮懡浠ら噷鐨勪富鏈哄悕涓€寰嬬敤 `thntime.fun`锛孠EX 鍙傛暟鐓ф棫瑕佸甫锛堟湰鏈?OpenSSH 9.5 涓嶆敮鎸佹湇鍔＄榛樿绠楁硶锛夈€?
**GitHub Actions 浠嶆槸绂佺敤鐘舵€?*锛歚gh workflow run docker-hub.yml --repo thntime/MoviePilot` 缁х画杩斿洖 422銆侫PI 灞傞潰宸茬‘璁よ缃畬鍏ㄦ甯革紙`actions/permissions` 涓?`enabled:true`銆乣selected-actions` 杩斿洖銆孉ll actions and workflows are allowed銆嶃€佷粨搴?`archived=false disabled=false`銆?5 涓?workflow 鍏ㄩ儴 `state=active`锛夛紝璇存槑绂佺敤鍙戠敓鍦?API 鐪嬩笉鍒扮殑灞傜骇锛屽彧鑳藉湪 GitHub 缃戦〉鐨?Actions 椤甸潰澶勭悊銆?
棰嗗宸查€夋嫨銆屽厛鍚敤 GitHub Actions锛岀瓑 CI 鍑洪暅鍍忋€嶏紝寰呭叾鎿嶄綔瀹屾垚鍚庤Е鍙戞瀯寤恒€?
## 涓婄嚎鍓嶅噯澶囧凡瀹屾垚锛?2-03 14:52锛?
涓嶄緷璧栭暅鍍忕殑閭ｉ儴鍒嗗厛鍋氫簡锛岄暅鍍忎竴鍑烘潵灏辫兘鐩存帴 pull锛?
- compose 澶囦唤锛歚/data/movie-pilot/docker-compose.yml.bak-202612031452`
- 鏃ч暅鍍忓洖婊氱偣锛歚/root/moviepilot-v3.rollback` 鈫?`sha256:eaacecbf26ffa4230be7ab21d07e20503fc0d04a80f73d5a3c45ca13f8a27b36`

## 绗洓杞鏍革紙12-03 14:55锛?
Actions 浠嶅叏閮?422锛圡oviePilot 鐨?sync-upstream 涓?docker-hub銆丮oviePilot-App 鐨?sync-upstream 閮借瘯浜嗭級銆傚凡鎶?API 灞傞潰鑳芥煡鐨勫叏鏌ュ畬锛岀粨璁烘槸绂佺敤鍙戠敓鍦?API 鐪嬩笉鍒扮殑灞傜骇锛?
- `actions/permissions` 鈫?`enabled: true`銆乣allowed_actions: all`
- `actions/permissions/selected-actions` 鈫?銆孉ll actions and workflows are allowed銆?- 浠撳簱 鈫?`archived=false`銆乣disabled=false`銆乣visibility=public`銆乣fork=true`锛坧arent 鏄?jxxghp/MoviePilot锛?- 15 涓?workflow 鈫?鍏ㄩ儴 `state=active`
- 璐﹀彿 鈫?free plan锛宲ublic 浠撳簱 Actions 鏃犻厤棰濋檺鍒?- 鏃?GitHub 閫氱煡

涓嬩竴姝ュ彧鑳介潬浜哄伐鍦ㄧ綉椤靛鐞嗭紝瑙併€屼笅涓€姝ャ€嶇 1 鏉°€?
## 鐢熶骇鍩虹嚎蹇収锛?2-03 15:05锛屼笂绾垮墠瀵圭収鐢級

```
瀹瑰櫒        moviepilot-v3  Up 2 days (healthy)
鍚庣鐗堟湰    APP_VERSION = 'v3.2.17.1'
鍓嶇鐗堟湰    FRONTEND_VERSION = 'v3.2.17.1'
闀滃儚        thntime/moviepilot-v3:latest  eaacecbf26ff  锛? 澶╁墠鏋勫缓锛?纾佺洏        /dev/nvme0n1p1  954G 鐢?33G  浣?922G
鏃ュ織        鏈€杩?300 琛岄噷 traceback/critical 璁℃暟 0
```

涓婄嚎鍚庤瀵规瘮锛歚APP_VERSION` 搴斿彉鎴?3.3.0 寮€澶达紝闀滃儚 ID 鍙樺寲锛屾棩蹇椾粛鏃?traceback锛岀綉鐩橀〉鍙敤銆?
Actions 绗簲銆佺鍏疆鎺㈡祴浠嶆槸 422銆傜瓑棰嗗鍦ㄧ綉椤靛惎鐢紝鎴栨敼璧?BLOCKED銆屼簲涔嬪洓銆嶇殑鏈湴鏋勫缓銆?
## 绗竷杞細琛ュ悎涓婃父涓€涓慨澶嶆彁浜わ紙12-03 15:20锛?
涓婃父鍦?12-03 03:58Z 鍙堟帹浜嗕竴涓彁浜わ紝鍚庣 behind 浠?0 鍙樻垚 1锛屽凡琛ュ悎锛?
- `c286157b fix storage snapshot type aliases (#7719)` 鈥斺€?瀛樺偍蹇収绫诲瀷鍒悕淇锛屾敼浜?`app/application/storage.py` 涓€琛岋紝鍔?38 琛屾祴璇?- 鏃犲啿绐侊紝merge 鎻愪氦 `5a92e6e34` 宸叉帹閫侊紝鍚庣 behind 鍥炲埌 0锛坅head=302锛?- 鐖朵粨鎸囬拡宸茶窡鍒?`5a92e6e34`锛坄37ae330`锛?
鍏朵綑鍏粨 behind 浠嶄负 0銆?*Actions 绗竷杞帰娴嬩粛鏄?422**锛屼笂绾夸粛鍗″湪闀滃儚銆?
## 绗叓杞細鏀硅蛋鏈嶅姟鍣ㄦ湰鍦版瀯寤猴紙12-03 15:25 璧凤級

Actions 杩炵画 8 杞?422锛岄瀵?14:50 閫変簡銆岀瓑 CI銆嶄絾姝ゅ悗鏈啀鍥炲簲锛実oal 鍙堣閲嶆柊婵€娲汇€備负浜嗕笉鍐嶇┖杞紝鏀硅蛋 BLOCKED銆屼簲涔嬪洓銆嶇殑鏈湴鏋勫缓璺緞鍏堟妸闀滃儚鍋氬嚭鏉モ€斺€?*鍙瀯寤洪暅鍍忥紝涓嶇鐢熶骇瀹瑰櫒**锛岄儴缃插墠浠嶈纭銆?
宸插仛锛?
1. `/data/build/backend` 涓?`/data/build/frontend-src` 鍚?`git clone --depth 1 -b v3`锛屽悗绔?`version.py` 涓?`v3.3.0`銆佸墠绔?`package.json` 涓?`3.3.0.0`锛岀‘璁ゆ媺鐨勬槸鍚堝苟鍚庣殑浠ｇ爜銆?2. 鍓嶇鐢?`node:24-slim` 瀹瑰櫒鏋勫缓锛堟湇鍔″櫒娌¤ node/yarn锛夛紝`yarn install --frozen-lockfile` + `yarn build` 鎴愬姛锛宍frontend-dist` 23M锛宍index.html` 瀛樺湪銆?3. `docker build -f docker/Dockerfile -t thntime/moviepilot-v3:local-3.3.0 .` 杩涜涓紙15:30 寮€濮嬶級銆?
鏋勫缓鑴氭湰钀藉湪 `/data/build/build.sh`锛屾棩蹇?`/data/build/build.log`銆?
娉ㄦ剰锛欴ockerfile 閲?`prepare_plugins` 涓?`prepare_resources` 涓や釜闃舵浼氳嚜宸变粠 `thntime/MoviePilot-Plugins` 鍜?`thntime/MoviePilot-Resources` 鎷?zip/bin锛屼笉闇€瑕佹湰鍦板噯澶囪繖涓や釜鐩綍銆?
## 第九轮：Actions 已启用，改回 CI 构建（12-03 15:42）

领导在 `https://github.com/thntime/MoviePilot/actions` 点完启用后：

- `gh workflow run docker-hub.yml` 触发成功，不再 422
- `version` job 已成功，把 version.py bump 到 **v3.3.0.0** 并提交（`f374a663 chore(version): 发布 v3.3.0.0 [skip ci]`）
- `build` job 进行中

改回任务书原本的 CI 路径（会推 Docker Hub `latest` 并建 Release），服务器上那个本地构建（`/data/build`，tag `local-3.3.0`）留作备选，不参与上线。

上线命令回到原方案：`docker compose pull && docker compose up -d`，compose 不用改 `pull_policy`。
